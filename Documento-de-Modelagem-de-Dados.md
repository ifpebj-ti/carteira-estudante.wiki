# Documento de Modelagem de Dados

Este documento detalha o modelo relacional, as entidades, os tipos enumerados (Enums) e a estratégia de migrações do banco de dados **PostgreSQL 15** do sistema **Carteira do Estudante Digital**.

---

## 1. Estratégia de Persistência e Migrações

- **SGBD:** PostgreSQL 15 (`postgres:15-alpine`).
- **Camada de Acesso a Dados (ORM):** **SQLAlchemy 2.x** com driver **`psycopg` 3** (`postgresql+psycopg://`), configurado em `backend/app/core/database.py` com `pool_pre_ping=True`.
- **Evolução de Esquema:** gerenciada por **Alembic** (`backend/alembic/` e `backend/alembic.ini`), com histórico versionado de migrações em `backend/alembic/versions/`:
  - `c16bd31abcb4` — reestruturação inicial de modelos (`pessoas`, `usuarios_sistema`, `movimentacoes`)
  - `64c3dfaf1b0b` — adição da coluna obrigatória `cpf`
  - `23ea59c86217` — timestamps de auditoria e `data_nascimento`
  - `5eb8a2e27a6d` — coluna `senha_hash` em `pessoas` (autenticação de titulares)
  - `bcc0729eb7be` — coluna `senha_hash` em `usuarios_sistema`
  - `df757df5473e` — remoção do escopo de refeitório (foco exclusivo em `PORTARIA`)
  - `815d914471b3` — ajuste de timestamps em `movimentacoes`
  - `26f2acd06ad6` — adição da modalidade `ESPECIALIZACAO_TECNICA`

---

## 2. Diagrama Entidade-Relacionamento (ER)

```mermaid
erDiagram
    PESSOAS ||--o{ MOVIMENTACOES : "possui"
    USUARIOS_SISTEMA ||--o{ MOVIMENTACOES : "registra"

    PESSOAS {
        int id PK
        string nome
        string cpf UK "11 dígitos numéricos"
        string matricula UK
        enum tipo_vinculo "ALUNO | PROFESSOR | SERVIDOR | COORDENACAO"
        enum modalidade "INTEGRADO | SUBSEQUENTE | SUPERIOR | ..."
        string curso "nullable, max 150"
        date data_nascimento "nullable"
        string status_matricula "default Ativo"
        boolean is_interno "default false"
        string email UK "nullable"
        string senha_hash "nullable (bcrypt)"
        string foto_url "nullable"
        string qr_code_hash UK "nullable"
        boolean status "default true"
        datetime created_at
        datetime updated_at "nullable"
        datetime deleted_at "nullable (soft delete)"
    }

    USUARIOS_SISTEMA {
        int id PK
        string nome
        string login UK
        string senha_hash "bcrypt"
        enum perfil "PORTEIRO | ADMIN"
        boolean status "default true"
        datetime created_at
        datetime updated_at "nullable"
        datetime deleted_at "nullable (soft delete)"
    }

    MOVIMENTACOES {
        int id PK
        int pessoa_id FK
        int operador_id FK
        enum local_acesso "PORTARIA"
        enum tipo "ENTRADA | SAIDA"
        datetime data_hora "default now()"
    }
```

---

## 3. Dicionário de Entidades e Regras

### 3.1. `pessoas` (`backend/app/models/pessoa.py`)
Representa os titulares da carteira digital (estudantes, professores, servidores e coordenação).

- **Chaves e unicidade:** `id` (PK), `cpf` (`String(11)`, `unique`, indexado e validado matematicamente nos dígitos verificadores em `PessoaBase`/`PessoaUpdate`), `matricula` (`unique`, indexado), `email` (`unique`, indexado, opcional) e `qr_code_hash` (`unique`, indexado, opcional).
- **Regra de negócio (`is_interno`):** indica se o estudante reside no campus (interno). Quando `true` e sem movimentação prévia no dia, a primeira leitura na portaria é registrada como `SAIDA` (sai do campus primeiro); para não internos, a primeira leitura inicia como `ENTRADA`.
- **Bloqueio de acesso (`status`):** quando `false`, impede login e faz a leitura do QR na portaria retornar acesso negado.
- **Exclusão lógica (`deleted_at`):** consultas de autenticação, listagem e scan filtram `deleted_at IS NULL`.

### 3.2. `usuarios_sistema` (`backend/app/models/usuario.py`)
Representa os operadores administrativos e da portaria.

- **Campos principais:** `id` (PK), `nome`, `login` (`unique`, indexado — pode ser login local ou e-mail institucional para Google SSO), `senha_hash` (`bcrypt` obrigatório), `perfil` (`PORTEIRO` ou `ADMIN`), `status` (ativo/inativo), além de `created_at`, `updated_at` e `deleted_at`.

### 3.3. `movimentacoes` (`backend/app/models/movimentacao.py`)
Registra cada passagem validada na portaria do campus.

- **Relacionamentos:** `pessoa_id` referencia `pessoas.id`; `operador_id` referencia `usuarios_sistema.id`.
- **Campos:** `local_acesso` (`PORTARIA`), `tipo` (`ENTRADA` ou `SAIDA`) e `data_hora` (`DateTime(timezone=True)` preenchida pelo banco via `func.now()`).

---

## 4. Domínios e Enums (`backend/app/models/enums.py`)

| Enum | Valores Permitidos |
| :--- | :--- |
| **`TipoVinculo`** | `ALUNO`, `PROFESSOR`, `SERVIDOR`, `COORDENACAO` |
| **`ModalidadeEnsino`** | `INTEGRADO`, `SUBSEQUENTE`, `SUPERIOR`, `QUALIFICACAO_PROFISSIONAL`, `POS_GRADUACAO`, `ESPECIALIZACAO_TECNICA` |
| **`LocalAcesso`** | `PORTARIA` |
| **`PerfilOperador`** | `PORTEIRO`, `ADMIN` |
| **`SentidoMovimentacao`** | `ENTRADA`, `SAIDA` |

---

## 5. Pontos de Atenção Operacional

- Conforme registrado no relatório de carga [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md), o `QueuePool` síncrono padrão (`pool_size=5`, `max_overflow=10`) é o principal gargalo sob picos acima de ~150 VUs concorrentes, tendo como evolução mapeada a migração para `AsyncEngine`/`AsyncSession` ou ajuste explícito do pool.
- O procedimento completo de backup (`pg_dump --format=custom`) e restauração (`pg_restore`) está documentado em [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md).
