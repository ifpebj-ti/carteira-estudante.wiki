# Guia de Segurança e Privacidade (LGPD)

Este documento centraliza as diretrizes de proteção de dados pessoais, privacidade e segurança da informação aplicadas ao sistema **Carteira do Estudante Digital — IFPE Campus Belo Jardim**, em conformidade com a **Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)** e com os controles implementados até a **Unidade 2**.

---

## 1. Princípios de Privacidade e Base de Tratamento

O tratamento de dados segue os princípios da **finalidade**, **adequação**, **necessidade (minimização)**, **segurança**, **prevenção** e **responsabilização**:

- **Finalidade específica:** os dados são tratados exclusivamente para identificação institucional digital (estudantes e servidores) e controle automatizado de entrada e saída na portaria do campus.
- **Minimização na coleta e exibição:** somente campos estritamente necessários à credencial institucional e à auditoria de acessos são armazenados e retornados em cada perfil de tela.
- **Segregação por contexto:** operadores de portaria e titulares recebem apenas o conjunto mínimo de atributos indispensáveis às suas operações.

---

## 2. Inventário de Dados Pessoais Tratados (PII) e Retenção

### 2.1 Dados Armazenados

| Entidade | Campos Tratados | Finalidade | Controles de Integridade e Privacidade |
| :--- | :--- | :--- | :--- |
| **`pessoas` (Titulares)** | `matricula`, `nome`, `cpf`, `email`, `data_nascimento`, `curso`, `modalidade`, `tipo_vinculo`, `status_matricula`, `is_interno`, `foto_url`, `status`, `card_version`, `deleted_at` | Emissão da carteira digital/impressa e validação de vínculo na portaria | `senha_hash` nunca é exposta em respostas da API; `email` normalizado com `.strip().lower()` e protegido por índice único funcional `uq_pessoas_lower_email` (`lower(email)`); `CheckConstraint` `ck_pessoas_status_matricula_valid` restringe `status_matricula` a valores institucionais válidos |
| **`usuarios_sistema` (Operadores)** | `nome`, `login`, `perfil` (`ADMIN`, `PORTEIRO`), `status`, `token_version`, `deleted_at` | Autenticação operacional e auditoria de registros | Senhas armazenadas apenas com hash **bcrypt** (`pwdlib`); `token_version` permite revogação imediata de sessões |
| **`movimentacoes` (Acessos)** | `pessoa_id`, `operador_id`, `tipo` (`ENTRADA`/`SAIDA`), `local_acesso`, `data_hora` | Registro de entrada/saída e auditoria de segurança do campus | Retenção vinculada ao histórico operacional; exclusão lógica (`deleted_at`) em titulares preserva integridade referencial sem apagar histórico de portaria |
| **`password_reset_tokens` (Recuperação)** | `token_hash`, `account_type`, `user_id`, `expires_at`, `used_at`, `created_at` | Redefinição temporária de senha com link de uso único | Armazena **apenas hash SHA-256** (nunca o token em claro); TTL de `30` minutos; limpeza automática de registros expirados e marcação atômica de `used_at` |

### 2.2 Minimização de Payloads por Contexto

- **Leitura na Portaria (`ScanResponse` em `POST /api/v1/movimentacao/scan`):** retorna exclusivamente `student_name`, `student_photo_url`, `student_tipo_vinculo`, `movement_type`, `local_acesso`, `status` e `created_at` — **não expõe** `cpf`, `email`, `matricula` ou `data_nascimento` na tela do porteiro.
- **Histórico para o Titular (`PessoaMovimentacaoResponse`):** oculta `operador_id` e `operador_nome`, exibindo ao estudante/servidor apenas sentido (`ENTRADA`/`SAIDA`), local e data/hora do próprio acesso.
- **Prevenção de Cache de Dados Pessoais:** todas as rotas da API (exceto `/static/`) incluem `Cache-Control: no-store, no-cache, must-revalidate` e `Cross-Origin-Resource-Policy: same-origin` (`backend/app/main.py`).
- **Logs Estruturados Sem PII:** o middleware de observabilidade (`backend/app/core/observability.py`) registra o template da rota FastAPI (ex.: `/api/v1/pessoas/{matricula}`) em vez de parâmetros concretos de URL (`_resolve_log_path`), evitando vazamento de matrículas, senhas ou tokens em logs JSON.

### 2.3 Retenção e Backups

- Cadastros desativados utilizam exclusão lógica (`deleted_at`) para preservar a rastreabilidade de portaria sem manter acesso ativo na catraca.
- Cópias de segurança do PostgreSQL são executadas pela rotina automatizada descrita em [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md), com política de retenção local e envio opcional para Object Storage S3/OCI.

---

## 3. Perfis de Acesso, RBAC e Prevenção de IDOR

A autorização autoritativa é aplicada no backend (`backend/app/api/dependencies/security.py`), complementada pelo roteamento preventivo no frontend (`frontend/proxy.ts`):

| Perfil | Escopo Permitido | Restrições e Guardas Anti-IDOR |
| :--- | :--- | :--- |
| **Titular (`Pessoa`)** | Acesso exclusivo à própria carteira (`/mobile/aluno`), foto de identificação, QR Code dinâmico e QR Code impresso em PDF | Consome estritamente rotas `/me` (`GET /api/v1/auth/pessoa/me` e `GET /api/v1/pessoas/me/printed-qr`), identificadas pelo cookie `HttpOnly` sem aceitar matrícula na URL. `verify_person_read_access` e `verify_photo_upload_access` exigem `actor.id == target.id`. Bloqueado (`403`) em `/admin`, `/mobile/leitor`, listagens e reemissão administrativa. |
| **Porteiro (`PORTEIRO`)** | Leitura de QR Codes (`/mobile/leitor`) e consulta do histórico recente da portaria (`/api/v1/movimentacao/historico`) | Não acessa `/admin` nem consulta fichas cadastrais completas (`GET /api/v1/pessoas` e `GET /api/v1/pessoas/{matricula}` retornam `403`). |
| **Administrador (`ADMIN`)** | Gestão cadastral completa (`/admin`), importação em lote (`.csv`, `.xlsx`, `.parquet`), impressão e reemissão de vias (`/{matricula}/printed-qr` e `/{matricula}/reissue-card`) | Rotas administrativas protegidas por `RoleChecker([PerfilOperador.ADMIN])`. |

---

## 4. Segurança de Sessão, QR Codes e Infraestrutura

### 4.1 Autenticação e Gestão de Sessão
- **Google OAuth2 / SSO Institucional:** valida e-mail verificado e restringe domínios autorizados (`GOOGLE_ALLOWED_DOMAINS`, incluindo `ifpe.edu.br`).
- **Cookies `HttpOnly` e Revogação no Logout:** o JWT (`HS256`) é gravado no cookie `access_token` (`HttpOnly`, `SameSite=Lax`, `Secure=True` em produção), sem uso de `localStorage`. Ao sair (`/api/v1/auth/logout`), os cookies são removidos simetricamente e `token_version` é incrementado no banco, invalidando imediatamente o JWT no servidor.
- **Alteração e Recuperação Segura de Senha:**
  - `POST /api/v1/auth/change-password` valida a senha atual, aplica política de senha forte (`>= 8` caracteres, maiúscula, minúscula, dígito, especial e teto de `72` bytes UTF-8), invalida tokens de reset pendentes, incrementa `token_version` e limpa o cookie de sessão (o frontend redireciona para login com estado limpo).
  - `POST /api/v1/auth/forgot-password` aplica anti-enumeração (`200 OK` neutro), grava apenas o **hash SHA-256** do token em `password_reset_tokens` (TTL de `30` minutos) e agenda o envio de e-mail via SMTP em `BackgroundTasks` sem expor tokens em logs.
  - `POST /api/v1/auth/reset-password` valida hash, expiração e uso único (`used_at IS NULL` sob `with_for_update()`), atualiza a senha e revoga sessões anteriores (`token_version`).
- **Proteção contra Enumeração e Força Bruta:** login aplica *timing equalizer* (`verify_password("", DUMMY_PASSWORD_HASH)`), limite de 72 bytes para `bcrypt` e **rate limiting** (`slowapi`) de `5/minute` nas rotas de login/OAuth/`change-password` (`RATE_LIMIT_AUTH`), `3/minute` em `forgot-password`/`reset-password` (`RATE_LIMIT_PASSWORD_RECOVERY`) e `30/minute` em consultas de cadastro (`RATE_LIMIT_PERSON_READ`).

### 4.2 Segurança dos QR Codes na Portaria
- **QR Code Dinâmico de Tela (`dynamic`):** validade de `180s` (`QR_CODE_EXPIRE_SECONDS`) com identificador único (`jti`) consumido na primeira leitura (`consume_dynamic_qr_token`), bloqueando compartilhamento de capturas de tela (*anti-replay*).
- **QR Code Impresso para PDF (`printed`):** emitido via `/api/v1/pessoas/me/printed-qr` (titular) ou `/api/v1/pessoas/{matricula}/printed-qr` (admin), vinculado à versão da via (`card_version`). Em caso de perda ou suspeita de compartilhamento, a administração executa `POST /api/v1/pessoas/{matricula}/reissue-card`, revogando imediatamente todas as vias anteriores.
- **Validação Rigorosa de Vínculo:** `validate_student_status` exige `status == True` e `status_matricula == "Ativo"`, negando acesso sempre que o vínculo estiver irregular. Tokens de sessão (`account_type`, `role`, `perfil`) são rejeitados pelo leitor da catraca.

### 4.3 Armazenamento de Fotos e Hardening de Produção
- **Upload de Fotos:** validado em streaming até `5 MB` (`.jpg`, `.jpeg`, `.png`, `.webp`), decodificado integralmente com **Pillow** (`verify()` + `load()`, máximo `25.000.000` pixels contra *decompression bombs*) e salvo em **Object Storage OCI S3** (`boto3` `s3v4`) com nomes aleatórios (`uuid4`).
- **Superfície de Produção e Proxy Reverso:**
  - Com `ENVIRONMENT=production`, `/docs`, `/redoc` e `/openapi.json` ficam desabilitados e `GET /health` retorna apenas `{"status": "ok"}` ou `{"status": "error"}`.
  - Proxy reverso **Nginx Proxy Manager (baseado em OpenResty / Nginx)** — em paridade com `infra/openresty/` e `infra/caddy/Caddyfile` — força **HTTPS/TLS**, aplica **Access Lists** nos painéis auxiliares e bloqueia externamente `/metrics` com `403 Forbidden`, enquanto `ProxyHeadersMiddleware` confia apenas nos hosts listados em `TRUSTED_PROXY_HOSTS`.
  - Frontend aplica `Content-Security-Policy` estrita, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy` e `HSTS` em produção.

---

## 5. Referências Técnicas no Repositório

- [`docs/security-lgpd.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/security-lgpd.md) — Documento versionado de conformidade LGPD e segurança.
- [`docs/adr/0008-rate-limiting-e-hardening-seguranca.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/adr/0008-rate-limiting-e-hardening-seguranca.md) — Decisão arquitetural sobre rate limiting, timing equalizer e hardening.
- [[Documento de Modelagem de Ameaças|Documento-de-Modelagem-de-Ameaças]] — Matriz STRIDE e automação com OWASP `pytm`.
- [[Guia de Boas Práticas de Desenvolvimento Seguro|Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro]] — Regras de codificação segura e gates de CI/CD.
