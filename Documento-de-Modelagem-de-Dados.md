# Documento de Modelagem de Dados

Este documento descreve a modelagem relacional atual do banco de dados **PostgreSQL 15** do sistema **Carteira do Estudante Digital (IFPE Campus Belo Jardim)**, implementada com **SQLAlchemy 2.x**, driver **psycopg 3** e versionamento de schema via **Alembic** (`backend/alembic/versions/`).

---

## 1. Diagrama Entidade-Relacionamento (DER)

```mermaid
erDiagram
    PESSOAS ||--o{ MOVIMENTACOES : "possui"
    USUARIOS_SISTEMA ||--o{ MOVIMENTACOES : "registra"
    PESSOAS ||--o{ USED_QR_TOKENS : "consome_jti"

    PESSOAS {
        int id PK
        string nome
        string cpf UK
        string matricula UK
        enum tipo_vinculo
        enum modalidade
        string curso
        date data_nascimento
        string status_matricula
        boolean is_interno
        string email UK "unique lower(email)"
        string senha_hash
        string foto_url
        string qr_code_hash UK
        boolean status
        int card_version
        int token_version
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    USUARIOS_SISTEMA {
        int id PK
        string nome
        string login UK
        string senha_hash
        enum perfil
        boolean status
        int token_version
        timestamptz created_at
        timestamptz updated_at
        timestamptz deleted_at
    }

    MOVIMENTACOES {
        int id PK
        int pessoa_id FK
        int operador_id FK
        enum local_acesso
        enum tipo
        timestamptz data_hora
    }

    USED_QR_TOKENS {
        string jti PK
        int pessoa_id "index"
        timestamptz expires_at "index"
        timestamptz used_at
    }

    PASSWORD_RESET_TOKENS {
        int id PK
        string token_hash UK
        string account_type
        int user_id "index"
        timestamptz expires_at "index"
        timestamptz used_at
        timestamptz created_at
    }
```

---

## 2. Tabelas e Restrições de Integridade

### 2.1 `pessoas` (`backend/app/models/pessoa.py`)
Armazena os titulares da carteira institucional (estudantes, professores, servidores e coordenação).

- **Chave primária:** `id` (`Integer`).
- **Identificadores únicos:** `cpf` (`String(11)`, `unique=True`), `matricula` (`String`, `unique=True`), `qr_code_hash` (`String`, legado opcional `unique=True`) e índice único funcional **`uq_pessoas_lower_email`** sobre `lower(email)`.
- **Credenciais e controle de versão:**
  - `senha_hash` (`String`, nullable para contas que acessam via Google SSO).
  - `card_version` (`Integer`, default `1`, `nullable=False`): versão da via impressa/PDF; incrementada via `POST /api/v1/pessoas/{matricula}/reissue-card` para revogar vias anteriores.
  - `token_version` (`Integer`, default `0`, `nullable=False`): contador server-side incrementado no `/logout` para invalidar JWTs de sessão emitidos anteriormente.
- **Vínculo e validação:**
  - `status` (`Boolean`, default `True`) e `status_matricula` (`String(50)`, default `"Ativo"`).
  - **`CheckConstraint` `ck_pessoas_status_matricula_valid`:** restringe `status_matricula` a `NULL` ou a `('Ativo', 'Suspenso', 'Cancelado', 'Trancado', 'Inativo', 'Expulso', 'Formado')`.
- **Auditoria e soft delete:** `created_at`, `updated_at`, `deleted_at` (`DateTime(timezone=True)`).

### 2.2 `usuarios_sistema` (`backend/app/models/usuario.py`)
Armazena os operadores do sistema (`ADMIN` e `PORTEIRO`).

- **Colunas principais:** `id` (PK), `nome`, `login` (`unique=True`), `senha_hash` (`nullable=False`), `perfil` (`PerfilOperador`), `status` (`Boolean`), `token_version` (`Integer`, default `0`), `created_at`, `updated_at`, `deleted_at`.

### 2.3 `movimentacoes` (`backend/app/models/movimentacao.py`)
Registra cada leitura validada na portaria.

- **Colunas principais:** `id` (PK), `pessoa_id` (FK -> `pessoas.id`), `operador_id` (FK -> `usuarios_sistema.id`), `local_acesso` (`LocalAcesso`), `tipo` (`SentidoMovimentacao`), `data_hora` (`DateTime(timezone=True)`, `server_default=func.now()`).

### 2.4 `used_qr_tokens` (`backend/app/models/used_qr_token.py`)
Registra os identificadores (`jti`) dos QR Codes dinâmicos já consumidos na catraca para impedir ataques de *replay* antes da expiração do JWT (`180s`).

- **Colunas principais:** `jti` (`String(64)`, PK), `pessoa_id` (`Integer`, indexado), `expires_at` (`DateTime(timezone=True)`, indexado), `used_at` (`DateTime(timezone=True)`, `server_default=func.now()`).

### 2.5 `password_reset_tokens` (`backend/app/models/password_reset_token.py`)
Armazena hashes **SHA-256** de tokens temporários e de uso único para redefinição de senha (`POST /api/v1/auth/forgot-password` e `/reset-password`).

- **Colunas principais:** `id` (`Integer`, PK), `token_hash` (`String(64)`, `unique=True`), `account_type` (`String(20)`), `user_id` (`Integer`, indexado), `expires_at` (`DateTime(timezone=True)`, indexado), `used_at` (`DateTime(timezone=True)`, nullable), `created_at` (`DateTime(timezone=True)`, `server_default=func.now()`).
- **Constraints e índices:** `CheckConstraint` `ck_password_reset_tokens_account_type` (`account_type IN ('operador', 'pessoa')`) e índice composto `ix_password_reset_tokens_account` (`account_type`, `user_id`).

---

## 3. Enums de Domínio (`backend/app/models/enums.py`)

| Enum | Valores Ativos | Observação |
| :--- | :--- | :--- |
| `TipoVinculo` | `ALUNO`, `PROFESSOR`, `SERVIDOR`, `COORDENACAO` | Tipo de vínculo institucional do titular |
| `ModalidadeEnsino` | `INTEGRADO`, `SUBSEQUENTE`, `SUPERIOR`, `QUALIFICACAO_PROFISSIONAL`, `POS_GRADUACAO`, `ESPECIALIZACAO_TECNICA` | Modalidade de curso (aplicável a discentes) |
| `LocalAcesso` | `PORTARIA` | Escopo `REFEITORIO` removido na migração `df757df5473e` |
| `PerfilOperador` | `PORTEIRO`, `ADMIN` | Escopo `INSPETOR_REFEITORIO` removido na migração `df757df5473e` |
| `SentidoMovimentacao` | `ENTRADA`, `SAIDA` | Alternância automática a cada leitura válida |

---

## 4. Histórico Completo de Migrações (Alembic)

A tabela abaixo lista a cadeia linear completa de migrações em `backend/alembic/versions/`, destacando as **7 migrações posteriores a `26f2acd06ad6`** até o `HEAD` atual (**`d9f2a4c6e801`**):

| Ordem | Revision ID | Revises | Descrição |
| :---: | :--- | :--- | :--- |
| 1 | `c16bd31abcb4` | *(base)* | Reestruturação inicial dos modelos (`pessoas`, `usuarios_sistema`, `movimentacoes`). |
| 2 | `23ea59c86217` | `c16bd31abcb4` | Adição de timestamps de auditoria e `data_nascimento`. |
| 3 | `815d914471b3` | `23ea59c86217` | Remoção de timestamps redundantes em `movimentacoes`. |
| 4 | `64c3dfaf1b0b` | `815d914471b3` | Adição de coluna obrigatória `cpf` em `pessoas`. |
| 5 | `26f2acd06ad6` | `64c3dfaf1b0b` | Inclusão da modalidade `ESPECIALIZACAO_TECNICA` em `ModalidadeEnsino`. |
| 6 | `bcc0729eb7be` | `26f2acd06ad6` | Adição da coluna `senha_hash` em `usuarios_sistema`. |
| 7 | `df757df5473e` | `bcc0729eb7be` | Remoção do escopo de refeitório (`REFEITORIO` e `INSPETOR_REFEITORIO`), limpando registros obsoletos e restringindo os enums para `PORTARIA`, `PORTEIRO` e `ADMIN`. |
| 8 | `5eb8a2e27a6d` | `df757df5473e` | Adição da coluna `senha_hash` (nullable) em `pessoas` para suportar login manual de titulares. |
| 9 | `9c4e7f2a8b10` | `5eb8a2e27a6d` | Normalização de dados, criação do índice único funcional `uq_pessoas_lower_email` (`lower(email)`) e da constraint `ck_pessoas_status_matricula_valid`. |
| 10 | `c3a8e5d2f104` | `9c4e7f2a8b10` | Adição de `pessoas.card_version` (default `1`) e criação da tabela `used_qr_tokens` (anti-replay do QR dinâmico). |
| 11 | `b7e4c1a9f203` | `c3a8e5d2f104` | Adição de `token_version` (default `0`) em `pessoas` e `usuarios_sistema` para revogação server-side de sessões JWT no logout. |
| 12 | `d9f2a4c6e801` **(HEAD)** | `b7e4c1a9f203` | Criação da tabela `password_reset_tokens` com índices e `CheckConstraint` de `account_type` para tokens SHA-256 de recuperação de senha. |
