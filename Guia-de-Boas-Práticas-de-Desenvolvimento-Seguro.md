# Guia de Boas Práticas de Desenvolvimento Seguro

Este guia consolida as diretrizes obrigatórias de codificação segura adotadas pela equipe do **Carteira do Estudante Digital**, alinhadas ao documento da disciplina e verificadas continuamente pela esteira de CI/CD.

---

## 1. Autenticação

- Senhas são armazenadas exclusivamente com hash **bcrypt** via `pwdlib` (`backend/app/core/security.py`), nunca em texto plano, com guarda de limite máximo de `72` bytes UTF-8 e **equalização de tempo (*timing equalizer*)** via `verify_password("", DUMMY_PASSWORD_HASH)` para evitar enumeração de contas.
- Tokens de sessão são emitidos com **PyJWT** (`HS256`, expiração configurável via `ACCESS_TOKEN_EXPIRE_MINUTES`) e gravados em **cookie `HttpOnly`** (`access_token`), com `SameSite=Lax` e `Secure=True` em `ENVIRONMENT=production`.
- No logout (`GET /api/v1/auth/logout`), os cookies são removidos simetricamente e `token_version` é incrementado no banco, garantindo **revogação server-side** do JWT antes da expiração natural.
- É proibido armazenar tokens JWT de sessão em `localStorage` ou `sessionStorage` no frontend; requisições autenticadas utilizam `credentials: "include"`.
- O fluxo **Google OAuth2 (`Authlib`)** exige e-mail verificado, restringe domínios autorizados (`GOOGLE_ALLOWED_DOMAINS`), autentica operadores e titulares ativos e redireciona erros controlados para `/` (`resolveGoogleSsoErrorMessage`).
- **QR Codes da carteira (`qr_crypto_service.py`):**
  - Tokens **dinâmicos** (`dynamic`, TTL de `180s`) possuem identificador único (`jti`) de **uso único** consumido na primeira leitura da catraca (*anti-replay*).
  - Tokens **impressos** (`printed`) para PDF são vinculados à versão da via (`card_version`), podendo ser revogados a qualquer momento pela administração (`reissue-card`).
  - O leitor da catraca valida `status == True` e `status_matricula == "Ativo"`, além de rejeitar qualquer token com claims de sessão (`account_type`, `role`, `perfil`).

---

## 2. Autorização (RBAC)

- **Nunca confiar apenas no frontend:** `frontend/proxy.ts` realiza redirecionamento de UX/UI, mas toda regra de permissão é imposta no backend (`backend/app/api/dependencies/security.py`).
- Endpoints administrativos (incluindo listagem/edição, importação em lote, `GET /api/v1/pessoas/{matricula}/printed-qr` e `POST /api/v1/pessoas/{matricula}/reissue-card`) exigem `RoleChecker([PerfilOperador.ADMIN])`.
- Endpoints da portaria exigem operador válido (`get_current_user`) e rejeitam tokens do tipo `pessoa` (`403 Forbidden`).
- A carteira do estudante no frontend (`/mobile/aluno`) utiliza exclusivamente rotas `/me` (`GET /api/v1/auth/pessoa/me` e `GET /api/v1/pessoas/me/printed-qr`), sem aceitar matrícula por parâmetro de URL (anti-IDOR).
- Endpoints de leitura detalhada (`GET /api/v1/pessoas/{matricula}`) e upload de foto (`POST /api/v1/pessoas/{pessoa_id}/photo`) aplicam verificação de posse/papel (`verify_person_read_access` e `verify_photo_upload_access`), impedindo acesso horizontal (IDOR) entre titulares e bloqueando `PORTEIRO` na consulta cadastral completa.

---

## 3. Validação de Entradas

- **Backend (Pydantic v2 + SQLAlchemy ORM + PostgreSQL):**
  - Todas as entradas passam por schemas Pydantic (`LoginRequest`, `PessoaBase`, `PessoaUpdate`, `ScanRequest`) com validação matemática de CPF (11 dígitos, dígitos repetidos e dígitos verificadores).
  - Integridade reforçada no PostgreSQL por índice único case-insensitive em e-mail (`uq_pessoas_lower_email`) e `CheckConstraint` de `status_matricula` (`ck_pessoas_status_matricula_valid`).
  - Listagem paginada limitada (`skip >= 0` e `1 <= limit <= 200` em `GET /api/v1/pessoas`) evitando extração irrestrita em massa.
  - Consultas ao banco usam ORM SQLAlchemy parametrizado — é proibido concatenar strings em queries SQL.
- **Frontend (TypeScript `strict: true` + sanitização de URLs):**
  - Tipagem estrita habilitada em `frontend/tsconfig.json` e verificada via `tsc --noEmit` no CI.
  - Renderização de fotos (`PessoaPhoto.tsx`) valida origens permitidas e bloqueia esquemas inseguros (`javascript:`, `//`).
  - Política de Segurança de Conteúdo (`Content-Security-Policy`) configurada em `frontend/next.config.js` sem `'unsafe-eval'` em produção, sem CDNs externas não utilizadas, com `object-src 'none'`, `base-uri 'self'`, `form-action 'self'` e `frame-ancestors 'none'`.

---

## 4. Upload de Arquivos

- **Fotos de perfil (`POST /api/v1/pessoas/{pessoa_id}/photo`):**
  - Limite máximo de **5 MB** lido em *streaming* (`read_upload_file_with_limit`).
  - Restrito a extensões e MIME types `.jpg/.jpeg`, `.png` e `.webp`.
  - Decodificação e verificação obrigatória com **Pillow** (`Image.verify()` + `load()`), limitando resolução máxima a `25_000_000` pixels contra *decompression bombs*, e nomeação aleatória (`uuid4`) no destino (OCI S3 ou `/static/photos`).
- **Importação em lote (`POST /api/v1/pessoas/upload`):**
  - Restrito ao perfil `ADMIN`, com limite de **10 MB** e **5.000 linhas** (`MAX_BATCH_IMPORT_ROWS`).
  - Validação estrutural prévia em `backend/app/core/upload.py` (magic bytes, detecção de null bytes e UTF-8 em CSV, limites de entradas e tamanho descomprimido em ZIP/XLSX e Parquet) antes do parsing com Polars (`infer_schema=False`) e validação linha a linha com `PessoaBase`.

---

## 5. Gerenciamento de Dependências

- Dependências fixadas por lockfiles determinísticos: `backend/uv.lock` (`uv sync --locked`) e `frontend/package-lock.json` (`npm ci`).
- **Dependabot** configurado em `.github/dependabot.yml` com varredura diária (`uv`, `npm` raiz e `frontend`) e semanal (`github-actions`).
- Substituição de bibliotecas abandonadas/vulneráveis (ex.: troca de `python-jose` por `PyJWT`).
- Varredura de imagens Docker (`backend` e `frontend`) com **Trivy** (`CRITICAL` e `HIGH` com `exit-code: 1`) a cada pipeline.

---

## 6. Segredos e Variáveis de Ambiente

- Segredos (`SECRET_KEY`, `DATABASE_URL`, `POSTGRES_PASSWORD`, `GOOGLE_CLIENT_SECRET`, chaves S3/OCI e chaves SSH) nunca devem ser commitados — utilizar `.env` local (ignorado pelo `.gitignore`), `.env.example` apenas com placeholders e GitHub Secrets na CI.
- O hook `detect-private-key` do `.pre-commit-config.yaml` impede commits acidentais com chaves privadas.
- O script `seed_db.py` é bloqueado por padrão caso `ENVIRONMENT` seja de produção e exige `SEED_DEFAULT_PASSWORD` explícito (ou gera senha aleatória descartável em dev/CI com `::add-mask::`).

---

## 7. Rate Limiting, Logs, Observabilidade e Cabeçalhos HTTP

- **Rate Limiting (`slowapi`):** configurado em `backend/app/core/rate_limit.py` (`RATE_LIMIT_AUTH=5/minute` nas rotas de login/OAuth e `RATE_LIMIT_PERSON_READ=30/minute` na leitura de `/pessoas/{matricula}`), retornando HTTP `429`. Desativável apenas em ensaios controlados de carga/testes via `RATE_LIMIT_ENABLED=false`.
- **Não registrar dados sensíveis em logs:** senhas, `SECRET_KEY`, tokens JWT completos e conteúdos privados nunca são registrados. Logs estruturados JSON (`backend/app/core/observability.py`) utilizam o template da rota (`_resolve_log_path`) para evitar vazamento de PII e validam `X-Request-ID` via regex contra *log injection*.
- **Hardening de produção e proxy:**
  - Com `ENVIRONMENT=production`, `/docs`, `/redoc` e `/openapi.json` são desabilitados e `GET /health` retorna apenas payload sanitizado (`{"status": "ok"}` ou `{"status": "error"}`).
  - `ProxyHeadersMiddleware` é registrado na camada mais externa (LIFO) aceitando apenas `TRUSTED_PROXY_HOSTS`.
  - O endpoint `/metrics` do Prometheus é bloqueado externamente com HTTP `403` no Nginx Proxy Manager (OpenResty) e no Caddy.
- **Cabeçalhos de segurança:**
  - Backend (`app/main.py`): `X-Content-Type-Options: nosniff`, `Cross-Origin-Resource-Policy` (`same-origin` na API / `cross-origin` em `/static/`), `Cache-Control: no-store, no-cache, must-revalidate` nas respostas da API e `Strict-Transport-Security` em produção/HTTPS.
  - Frontend (`next.config.js`): `poweredByHeader: false` (oculta `X-Powered-By`), `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `CSP` e `HSTS` em produção.
- **Tratamento de erros:** exceções internas são convertidas em mensagens controladas (`HTTPException` / `ApiError`), evitando vazamento de *stack traces* ao cliente.

---

## 8. Verificações Automatizadas Obrigatórias (CI/CD e Pré-Commit)

Antes de qualquer merge na branch `main` (`docs/branch-protection.md`), o workflow `.github/workflows/ci.yml` e o `.pre-commit-config.yaml` exigem aprovação em:
- **Lint & SAST Backend:** `ruff check .` (incluindo regras `S` do `flake8-bandit`), `ruff format --check .` e `bandit -r app/ -ll -ii`.
- **Lint, Tipagem & Testes Frontend:** `npm run lint`, `npm run typecheck` (`tsc --noEmit` com `strict: true`) e `npm run test:coverage` (`99%` statements/functions/lines e `98%` branches em `vitest.config.ts`).
- **Testes Backend:** `pytest --cov=app --cov-branch --cov-fail-under=90` (gate mínimo obrigatório de **90%** configurado em `backend/pyproject.toml` e `.github/workflows/ci.yml`, com meta de engenharia >95%/99%, cobrindo RBAC, anti-IDOR, rate limiting, observabilidade e headers).
- **DAST:** **OWASP ZAP Baseline** autenticado no backend (`http://localhost:8000`) e no frontend (`http://localhost:3000`).
- **Containers e Dependências:** **Trivy** (`CRITICAL,HIGH`, `exit-code: 1`) nas imagens do backend e do frontend, além de **0 alertas altos/críticos no Dependabot**.
- **Modelagem de Ameaças e Releases:** **OWASP pytm** em `.github/workflows/threat-model.yml` e **Semantic Release** (`.github/workflows/release.yml`) mantendo tags, releases e `CHANGELOG.md` atualizados.
