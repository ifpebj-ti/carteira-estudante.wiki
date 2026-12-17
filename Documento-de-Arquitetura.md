# Documento de Arquitetura

Este documento descreve a arquitetura geral, a stack tecnológica, os módulos principais, o fluxo de dados e as integrações do sistema **Carteira do Estudante Digital — IFPE Campus Belo Jardim** no estado atual da **Unidade 2**.

---

## 1. Visão Geral da Arquitetura

O projeto é organizado como um **monorepo** contendo aplicações desacopladas em contêineres Docker:

- **`frontend/`**: aplicação web e mobile-first construída com **Next.js 16 (App Router)**, servida em modo `standalone` (`Node.js 26`).
- **`backend/`**: API REST em **Python 3.11 + FastAPI**, utilizando **SQLAlchemy 2.x** (`psycopg 3`), **Alembic** para migrações e **`uv`** (`pyproject.toml` + `uv.lock`) para gerenciamento determinístico de dependências.
- **`db`**: banco relacional **PostgreSQL 15** (`postgres:15-alpine`) com volume persistente.
- **Armazenamento de Objetos (Object Storage):** integração S3-compatível via `boto3` para fotos de perfil em produção (OCI Object Storage), com fallback automático para disco local (`/static/photos`) em desenvolvimento.
- **Infraestrutura e Observabilidade em Produção:** execução conteinerizada em VM IaaS na Oracle Cloud com **proxy reverso Nginx Proxy Manager (OpenResty) + HTTPS e Access Lists**, gerenciamento de contêineres via **Dockge**, métricas de host/contêiner via **Glances** e logs centralizados via **Dozzle**.

```mermaid
flowchart TB
    subgraph Users["Usuários"]
        Titular["Titular (Estudante / Servidor)"]
        Porteiro["Porteiro (Portaria)"]
        Admin["Administrador"]
    end

    subgraph Edge["Borda / Produção (Oracle Cloud VM)"]
        ProxyRev["Nginx Proxy Manager / OpenResty (HTTPS + Access List)"]
    end

    subgraph Frontend["Frontend - Next.js 16 Standalone (:3000)"]
        RouteGuard["proxy.ts (RBAC via Cookie HttpOnly)"]
        Login["/, /esqueci-senha, /redefinir-senha (Login, SSO e Recuperação)"]
        Wallet["/mobile/aluno (Carteira + QR Dinâmico/PDF + Foto)"]
        Scanner["/mobile/leitor (Leitor QR + zxing_reader.wasm local)"]
        AdminUI["/admin (Dashboard, Alunos, Detalhes, Edição, Movimentações)"]
    end

    subgraph Backend["Backend - FastAPI (:8000)"]
        Auth["/api/v1/auth (Login, Google SSO, /me, /pessoa/me, Senhas)"]
        Pessoas["/api/v1/pessoas (CRUD, Printed QR/Reissue, Upload Polars, Foto Pillow)"]
        Mov["/api/v1/movimentacao (Scan QR JWT e Histórico)"]
        Health["/health (API + PostgreSQL)"]
    end

    subgraph Persistence["Persistência & Storage"]
        PG[("PostgreSQL 15 + Alembic")]
        S3["OCI Object Storage S3 (ou /static/photos local)"]
    end

    subgraph Ops["Observabilidade e Gestão (VM)"]
        Dockge["Dockge (Stacks/Contêineres)"]
        Glances["Glances (Métricas Host/Contêineres)"]
        Dozzle["Dozzle (Logs em Tempo Real)"]
    end

    Titular --> ProxyRev
    Porteiro --> ProxyRev
    Admin --> ProxyRev

    ProxyRev --> RouteGuard
    RouteGuard --> Login
    RouteGuard --> Wallet
    RouteGuard --> Scanner
    RouteGuard --> AdminUI

    Login -->|"POST /login | OAuth2"| Auth
    Wallet -->|"Cookie HttpOnly"| Auth
    Wallet -->|"Upload Foto"| Pessoas
    Scanner -->|"Scan & Histórico"| Mov
    AdminUI -->|"Gestão & Auditoria"| Pessoas

    Auth --> PG
    Pessoas --> PG
    Mov --> PG
    Health --> PG
    Pessoas --> S3
```

---

## 2. Stack Tecnológica Atual

| Camada | Tecnologias e Ferramentas |
| :--- | :--- |
| **Frontend** | Next.js 16 (App Router, `output: "standalone"`), React 19, TypeScript (`strict: true`), Tailwind CSS 4, `qrcode.react`, `@yudiel/react-qr-scanner` + `zxing-wasm` (WASM local), `lucide-react`. |
| **Qualidade / Testes Frontend** | ESLint (`eslint-config-next`, `unused-imports`), Prettier, `tsc --noEmit`, Vitest + Testing Library + `@vitest/coverage-v8`. |
| **Backend** | Python 3.11, FastAPI, Uvicorn, Pydantic v2, SQLAlchemy 2.x, `psycopg` 3, Alembic, Polars, PyArrow, OpenPyXL, Pillow, PyJWT, `pwdlib[bcrypt]`, Authlib, `boto3`. |
| **Toolchain / Testes Backend** | `uv` (`pyproject.toml`, `uv.lock`), Ruff (`ruff check` / `ruff format`), Bandit (SAST), Pytest + `pytest-cov` (cobertura mínima 90%), Grafana k6 (carga). |
| **Banco de Dados & Storage** | PostgreSQL 15 (`postgres:15-alpine`), OCI Object Storage (S3 API) com fallback `/static/photos`. |
| **CI/CD & Segurança** | GitHub Actions (`ci.yml`, `release.yml`, `threat-model.yml`), GHCR (`linux/amd64`, `linux/arm64`), Trivy, OWASP ZAP (DAST), OWASP pytm, Dependabot, Semantic Release. |
| **Operação & Observabilidade** | Docker / Docker Compose, Nginx Proxy Manager (OpenResty), Dockge, Glances, Dozzle, script `backup_db.py` (`pg_dump` + retenção + S3). |

---

## 3. Módulos Principais

### 3.1. Frontend (`frontend/`)
- **`proxy.ts`:** intercepta navegações e aplica isolamento RBAC a partir do cookie `HttpOnly` `access_token`, liberando as rotas públicas (`/`, `/esqueci-senha` e `/redefinir-senha`) e redirecionando sessões ausentes, expiradas ou incompatíveis com a rota (`/admin`, `/mobile/leitor`, `/mobile/aluno`).
- **`services/api.ts`, `services/auth.ts`, `services/labels.ts`, `services/password.ts`, `services/printedQr.ts`:** clientes HTTP com `credentials: "include"`, validação client-side da política de senhas, mapeamento de erros de Google SSO e emissão de QR impresso/reemissão.
- **`app/page.tsx`, `app/esqueci-senha/page.tsx`, `app/redefinir-senha/page.tsx`:** login híbrido com banners de status, solicitação de recuperação de senha (`POST /forgot-password`) e redefinição por token único de 30 minutos (`POST /reset-password`).
- **`components/ui/ChangePasswordModal.tsx` e `PasswordRequirements.tsx`:** modal compartilhado nos layouts `AdminLayout` e `MobileLayout` para alteração de senha autenticada (`POST /change-password`) com limpeza de sessão e redirecionamento para `/?notice=password-changed`.
- **`app/mobile/aluno/page.tsx`:** carteira digital do titular exclusivamente via `/me` com QR dinâmico anti-replay renovado periodicamente, modal de ampliação, exportação em PDF offline (`GET /me/printed-qr`), histórico de acessos e upload de foto.
- **`app/mobile/leitor/page.tsx`:** leitor de QR Code para portaria utilizando `zxing_reader.wasm` hospedado localmente em `/wasm/zxing_reader.wasm` e aba de histórico recente.
- **`app/admin/`:** dashboard de métricas diárias, listagem/busca/paginação de alunos, importação em lote CSV, visualização de perfil individual com impressão/reemissão de via (`/{matricula}/printed-qr` e `/{matricula}/reissue-card`), edição cadastral (`PATCH`) e auditoria de movimentações.
- **`next.config.js`:** headers OWASP (`Content-Security-Policy` sem `'unsafe-eval'` em produção e sem CDNs não utilizadas, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `HSTS` em produção e `poweredByHeader: false`).

### 3.2. Backend (`backend/app/`)
- **`api/routers/auth.py`:** login unificado (`POST /api/v1/auth/login` e `/pessoa/login`), OAuth2 Google (`/login/google`, `/callback`), alteração e recuperação de senha (`/change-password`, `/forgot-password`, `/reset-password`), logout com revogação via `token_version` e remoção do cookie `HttpOnly`, perfil autenticado (`/me`, `/pessoa/me`) e listagem de operadores (`/usuarios`).
- **`api/routers/pessoas.py`:** listagem paginada, consulta detalhada por matrícula, atualização parcial (`PATCH`), QR impresso (`/me/printed-qr`, `/{matricula}/printed-qr`) e reemissão de via (`POST /{matricula}/reissue-card`), upload assíncrono de foto (`POST /{pessoa_id}/photo`) e importação em lote (`POST /upload` aceitando `.csv`, `.xlsx` e `.parquet`).
- **`api/routers/movimentacao.py`:** validação de QR Token JWT dinâmico (anti-replay `jti`) e impresso (`card_version`) e registro de passagem (`POST /scan`), além de listagem recente (`GET /historico`).
- **`api/routers/health.py`:** endpoint `GET /health` verificando conectividade da API e execução de `SELECT 1` no PostgreSQL (payload sanitizado).
- **`services/`:** `qr_crypto_service.py` (assinatura e validação JWT de QR Code), `password_reset_service.py` (tokens SHA-256 de uso único e envio assíncrono SMTP), `movimentacao_service.py` (regra de alternância Entrada/Saída e anti-replay), `upload_service.py` (parsing e validação via Polars), `photo_upload_service.py` + `storage_service.py` (Pillow + S3/OCI ou disco local).

---

## 4. Fluxo Básico de Dados

1. **Autenticação:** o usuário envia credenciais para `/api/v1/auth/login` (ou conclui o fluxo OAuth2 Google em `/api/v1/auth/callback`). O backend valida a senha com `bcrypt` (`pwdlib`), gera um JWT (`HS256`) e grava o cookie `HttpOnly` `access_token`.
2. **Emissão do QR Code Dinâmico:** ao acessar `/mobile/aluno`, o frontend consulta `GET /api/v1/auth/pessoa/me`; o backend assina um `qr_token` JWT com TTL curto (`180s`) contendo apenas `sub` e `exp`.
3. **Validação na Portaria:** o porteiro escaneia o QR Code em `/mobile/leitor`, que envia `POST /api/v1/movimentacao/scan` com `qr_code_hash` e `local_acesso: "PORTARIA"`. O backend valida assinatura, expiração, rejeita tokens de sessão, verifica `Pessoa.status`, determina o próximo sentido (`ENTRADA`/`SAIDA`) e persiste em `movimentacoes`.
4. **Gestão e Importação:** o administrador consulta registros e importa planilhas em `POST /api/v1/pessoas/upload`; o backend valida estrutura/magic bytes e linhas via Polars + Pydantic antes de enfileirar o `bulk_upsert` em `BackgroundTasks`.

---

## 5. Decisões Arquiteturais (ADRs)

As principais decisões arquiteturais estão registradas em [`docs/adr/README.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/adr/README.md):

- `ADR-0001`: Organização em Monorepo com Frontend Next.js e Backend FastAPI
- `ADR-0002`: Autenticação Híbrida (Cookie `HttpOnly` + Google OAuth2) e RBAC em Camadas
- `ADR-0003`: QR Code Dinâmico Assinado via JWT e Leitor Web com WASM Local
- `ADR-0004`: Persistência PostgreSQL + Alembic e Toolchain Python com `uv` e `Ruff`
- `ADR-0005`: Armazenamento de Fotos em Object Storage S3-Compatível (OCI) com Fallback Local
- `ADR-0006`: Importação em Lote Assíncrona com Polars e Validação Estrita de Planilhas
- `ADR-0007`: Pipeline CI/CD Multi-arquitetura, DAST/SAST/Trivy e Deploy com Rollback
- `ADR-0008`: Rate Limiting, Timing Equalizer no Login e Endurecimento de Produção
