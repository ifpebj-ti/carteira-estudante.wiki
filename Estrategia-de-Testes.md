# Estratégia de Testes

Este documento define a estratégia de testes do sistema **Carteira do Estudante Digital (IFPE Campus Belo Jardim)**, detalhando o que é testado, os tipos de testes adotados, as metas de cobertura, os critérios obrigatórios antes de Pull Requests e como executar e interpretar os resultados.

---

## 1. O Que Será Testado

### 1.1. Backend (`backend/tests/`)
- **Autenticação e Autorização (RBAC):** login unificado manual (`POST /api/v1/auth/login`), login de titular (`/pessoa/login`), OAuth2 Google (`/login/google`, `/callback`), emissão/validação de JWT em cookie `HttpOnly`, bloqueio de contas inativas, isolamento de privilégios (`ADMIN`, `PORTEIRO`, `Titular`) e proteção contra IDOR (`test_auth.py`, `test_security.py`, `test_rbac_authorization.py`).
- **Gestão de Pessoas e Uploads:** listagem, busca por matrícula, atualização parcial (`PATCH`), validação matemática de CPF, upload assíncrono de foto com Pillow (`test_photo_upload_service.py`, `test_storage_service.py`), e importação em lote (`.csv`, `.xlsx`, `.parquet`) com validação de estrutura/magic bytes e limites (`test_upload.py`, `test_upload_service.py`, `test_pessoa_repository.py`, `test_alunos.py`).
- **Controle de Portaria e QR Code Dinâmico:** geração e validação de `qr_token` JWT (`180s`), rejeição de tokens de sessão como QR Code, alternância automática de `ENTRADA`/`SAIDA` (incluindo regra de residentes `is_interno`) e histórico (`test_qr_crypto_service.py`, `test_movimentacao_service.py`, `test_movimentacao.py`).
- **Infraestrutura, Saúde, Segurança HTTP e Scripts:** `/health` (`test_health.py`), headers de segurança da API (`test_security_headers.py`), sessão de banco (`test_database.py`), `seed_db.py` (`test_seed_db.py`) e `backup_db.py` (`test_backup_db.py`).

### 1.2. Frontend (`frontend/__tests__/`)
- **Roteamento e RBAC (`proxy.test.ts`):** redirecionamento por tipo de conta/papel (`ADMIN`, `PORTEIRO`, `pessoa`), limpeza de cookies expirados/malformados e isolamento de rotas privadas.
- **Cabeçalhos de Segurança e CSP (`next.config.test.ts`):** validação de `poweredByHeader: false`, `Content-Security-Policy` sem `'unsafe-eval'` ou CDNs externas em produção, `X-Frame-Options`, `X-Content-Type-Options` e HSTS condicional.
- **Serviços e Utilitários (`services/`):** cliente HTTP `api.ts`, helpers de sessão/Google SSO (`auth.test.ts`), formatação de vínculos/locais (`labels.test.ts`).
- **Páginas e Componentes (`app/` e `components/`):** fluxos de login (`login.test.tsx`), carteira digital e upload de foto (`mobile-aluno.test.tsx`), leitor QR da portaria (`mobile-leitor.test.tsx`), painel admin (`admin-dashboard.test.tsx`, `admin-alunos-edit.test.tsx`, `admin-aluno.test.tsx`, `admin-movimentacoes.test.tsx`), layouts (`layouts.test.tsx`) e componentes de UI (`PessoaPhoto.test.tsx`, `AppVersionBar.test.tsx`, `Button.test.tsx`, `Input.test.tsx`).

### 1.3. Carga e Desempenho (`backend/tests/load/load_test.js`)
- Avaliação com **Grafana k6** em cenários de carga moderada (`100 VUs`) e pico (`1.000 VUs`) sobre `/health`, `/api/v1/auth/pessoa/me`, `/api/v1/pessoas/{matricula}` e `/api/v1/auth/pessoa/login` (relatório em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md)).

---

## 2. Tipos de Testes Utilizados

| Tipo | Ferramentas | Finalidade |
| :--- | :--- | :--- |
| **Testes Unitários** | `pytest` (backend) / `Vitest` (frontend) | Validar funções puras, serviços (QR JWT, alternância Entrada/Saída, Polars, Pillow, `auth.ts`, `api.ts`), validadores Pydantic e componentes isolados. |
| **Testes de Integração** | `pytest` + `FastAPI TestClient` + PostgreSQL | Validar endpoints reais da API integrados ao SQLAlchemy/PostgreSQL, transações, uploads e regras de autorização RBAC (`test_rbac_authorization.py`). |
| **Testes de Interface / Componentes** | `Vitest` + `React Testing Library` + `jsdom` | Validar renderização, estados de carregamento/erro, validação de formulários, modais e interações de usuário nas telas Next.js. |
| **Testes de Segurança (SAST / DAST / Container)** | `Ruff` (`S`), `Bandit`, `OWASP ZAP`, `Trivy`, `OWASP pytm` | Detectar vulnerabilidades estáticas, falhas dinâmicas em runtime no backend/frontend e CVEs em dependências e imagens Docker. |
| **Testes de Carga** | `Grafana k6` | Medir latência (`p95`), vazão e identificar gargalos de concorrência em banco e CPU (`bcrypt`). |

---

## 3. Meta de Cobertura

- **Meta mínima obrigatória do projeto:** **> 90%** de cobertura no código crítico (exigida automaticamente na pipeline de CI do backend com `--cov-fail-under=90`).
- **Backend (`backend/pyproject.toml`):** cobertura monitorada via `pytest-cov` (`--cov=app --cov-branch`) com falha automática abaixo de **90%** e publicação de badges (`coverage-lines.svg` e `coverage-branches.svg`) no `README.md`.
- **Frontend (`frontend/vitest.config.ts`):** cobertura monitorada via `@vitest/coverage-v8` (`statements: 99`, `branches: 98`, `functions: 99`, `lines: 99`, além de thresholds mínimos de `95%` em módulos críticos) e publicada como artefato `frontend-coverage` no GitHub Actions.

---

## 4. Testes Obrigatórios Antes de Pull Request (PR)

Conforme a proteção da branch `main` ([`docs/branch-protection.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/branch-protection.md)) e o workflow `.github/workflows/ci.yml`, toda PR só pode ser mergeada após passar obrigatoriamente por:

1. **Backend:**
   - Lint/segurança estática: `ruff check .` e `bandit -r app/ -ll -ii`.
   - Suíte completa (`pytest --cov=app --cov-branch --cov-fail-under=90`).
2. **Frontend:**
   - Lint (`npm run lint`), tipagem estrita (`npm run typecheck` — `tsc --noEmit`) e testes com cobertura (`npm run test:coverage`).
3. **Segurança e Build (CI):**
   - Build das imagens Docker (`backend` e `frontend`), scan **Trivy** (`CRITICAL,HIGH` sem falhas) e **OWASP ZAP Baseline** (backend autenticado e frontend).

---

## 5. Como Executar os Testes

### 5.1. Backend (via Docker Compose — recomendado)

Com o ambiente ativo (`docker compose up -d db backend`):

```bash
docker compose exec backend ruff check .
docker compose exec backend bandit -r app/ -ll -ii
docker compose exec -T backend pytest --cov=app --cov-branch --cov-fail-under=90
```

*(Localmente na pasta `backend/` com `uv`: `uv sync --locked` e `uv run pytest`.)*

### 5.2. Frontend (pasta `frontend/`)

```bash
cd frontend
npm ci
npm run lint
npm run typecheck
npm run test:coverage
```

### 5.3. Testes de Carga (`k6`)

Com `db` e `backend` em execução:

```bash
docker run --rm --network host --env-file .env -i grafana/k6 run - < backend/tests/load/load_test.js
```

---

## 6. Como Ler os Resultados

- **Pytest (`backend`):**
  - Ao final da execução, o terminal exibe o total de testes (`passed`/`failed`) e a tabela de cobertura por módulo com a coluna `Missing` (linhas não cobertas) e o percentual total (`TOTAL`). Se ficar abaixo de `90%`, o comando encerra com erro (`FAIL Required test coverage of 90% not reached`).
  - No CI, o arquivo `coverage.xml` alimenta os badges **Coverage Lines** e **Coverage Branches** exibidos no `README.md`.
- **Vitest (`frontend`):**
  - O terminal exibe cada arquivo `.test.ts/.test.tsx` aprovado/reprovado e a tabela `Coverage report from v8` (`% Stmts`, `% Branch`, `% Funcs`, `% Lines` e `Uncovered Line #s`).
  - Relatórios HTML e JSON detalhados são gerados em `frontend/coverage/` (e disponibilizados no artefato `frontend-coverage` do GitHub Actions).
- **Segurança (CI — Trivy e OWASP ZAP):**
  - O **Trivy** imprime a tabela de CVEs por severidade; qualquer vulnerabilidade `CRITICAL` ou `HIGH` com correção disponível falha o job (`exit-code: 1`).
  - O **OWASP ZAP** publica os artefatos `zap_scan_backend` e `zap_scan_frontend` na aba *Actions* caso haja alertas não ignorados em `.zap/rules.tsv`.
- **Carga (`k6`):**
  - Avaliar `http_req_failed`, `http_req_duration` (`med`, `p(90)`, `p(95)`) e os `thresholds` definidos no script, comparando com os parâmetros registrados em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md).
