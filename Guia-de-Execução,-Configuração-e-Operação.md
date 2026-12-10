# Guia de Execução, Configuração e Operação – Carteira Estudantil Web

Este documento define o procedimento operacional padrão (POP) para o provisionamento e execução local do ecossistema da Carteira Estudantil Web IFPE. A arquitetura adota a conteinerização completa da aplicação para garantir o princípio de paridade entre desenvolvimento e produção, assegurando a padronização e reprodutibilidade do ambiente de forma isolada.

## 1. Requisitos de Infraestrutura

Para garantir a orquestração adequada dos serviços e evitar conflitos de dependências, o sistema operacional do desenvolvedor deve possuir as seguintes ferramentas instaladas:

* **Git:** Versão 2.30 ou superior.
* **Docker Engine:** Versão 20.10 ou superior.
* **Docker Compose:** Versão V2.
* *Observação para sistemas Windows:* É estritamente recomendado o uso do Docker Desktop configurado com o backend WSL2 (Windows Subsystem for Linux) para otimizar o desempenho de I/O na montagem de volumes do banco de dados.
* *Opcional (execução direta no host fora de contêineres):* **Python 3.11+** com **[uv](https://docs.astral.sh/uv/)** (para o `backend/`) e **Node.js 26+** com **npm** (para o `frontend/`).

## 2. Preparação do Ambiente e Credenciais

### 2.1. Clonagem do Repositório
Realize o clone do repositório oficial da instituição e acesse o diretório raiz:

```bash
git clone https://github.com/ifpebj-ti/carteira-estudante.git
cd carteira-estudante
```

### 2.2. Mapeamento de Variáveis de Ambiente (.env)
Em conformidade com as diretrizes de governança e práticas de segurança do projeto, credenciais e dados sensíveis não devem ser mantidos no código-fonte. Crie o arquivo `.env` na raiz do repositório a partir do template oficial `.env.example`:

```bash
cp .env.example .env
```

> No PowerShell (Windows): `Copy-Item .env.example .env`

O Docker Compose injetará essas variáveis de forma dinâmica nos respectivos contêineres. Parâmetros principais esperados no `.env`:

```text
# Infraestrutura: Banco de Dados (PostgreSQL)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=senha_exemplo_aqui
POSTGRES_DB=carteira_estudantil
POSTGRES_PORT=5432

# Backend: API FastAPI (SQLAlchemy + psycopg 3)
DATABASE_URL=postgresql+psycopg://postgres:senha_exemplo_aqui@db:5432/carteira_estudantil
ENVIRONMENT=development
SEED_DEFAULT_PASSWORD=sua_senha_local_de_teste
API_PORT=8000

# Autenticação JWT e OAuth2 Google (OAuth opcional em dev local)
SECRET_KEY=gerar_uma_chave_aleatoria_em_producao
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

# Frontend: Next.js
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_APP_VERSION=dev
INTERNAL_API_URL=http://backend:8000
FRONTEND_URL=http://localhost:3000
PORT=3000

# Object Storage S3-compatível / OCI (opcional em dev; usa /static/photos como fallback)
S3_ENDPOINT_URL=
S3_ACCESS_KEY_ID=
S3_SECRET_ACCESS_KEY=
S3_BUCKET_NAME=
S3_REGION=sa-saopaulo-1
S3_PUBLIC_BASE_URL=
```

## 3. Orquestração e Deploy Local

### 3.1. Subir os contêineres
Para provisionar a infraestrutura completa (`db`, `backend`, `frontend` e `cloudbeaver`), execute o comando abaixo a partir do diretório raiz do projeto, onde o arquivo `docker-compose.yml` está alocado:

```bash
docker compose up --build -d
```

* `--build`: Determina a reconstrução das imagens (`backend/Dockerfile` utilizando `uv sync --locked` e `frontend/Dockerfile`), assegurando a aplicação das definições mais recentes listadas em `backend/uv.lock` e `frontend/package-lock.json`.
* `-d` (*Detached mode*): Executa os processos em segundo plano, liberando o terminal.

### 3.2. Aplicar migrações e popular dados iniciais
Após o banco de dados iniciar, execute as migrações do Alembic para criar o esquema das tabelas:

```bash
docker compose exec backend alembic upgrade head
```

Para popular o banco em ambiente de desenvolvimento/teste com usuários operadores e titulares de exemplo, execute o script `seed_db.py` informando uma senha via `SEED_DEFAULT_PASSWORD` (o script bloqueia a execução caso `ENVIRONMENT` seja `production`):

```bash
docker compose exec -e ENVIRONMENT=development -e SEED_DEFAULT_PASSWORD="SuaSenhaLocal123" backend python scripts/seed_db.py
```

Contas criadas pelo seed (login manual na tela inicial `/` com a senha definida em `SEED_DEFAULT_PASSWORD`):
* **Administrador:** `admin_teste`
* **Porteiro:** `porteiro_teste`
* **Estudante:** `20241EWBJ0999` ou `aluno_teste@discente.ifpe.edu.br`

## 4. Auditoria de Serviços e Health Checks

A inicialização e configuração do ciclo de vida dos contêineres exigirá um breve período durante a primeira execução. Para validar a integridade operacional da arquitetura, proceda com as seguintes verificações nos respectivos endereços:

### 4.1. Verificação da API e Banco de Dados (Backend)
**Health Check de Integração:** Acesse `http://localhost:8000/health`. A resposta deve validar o tráfego HTTP e a comunicação ativa do SQLAlchemy com o PostgreSQL:
```json
{
  "status": "ok",
  "database": "connected",
  "message": "API e banco de dados operando normalmente."
}
```
**Documentação da API (Swagger UI):** Acesse `http://localhost:8000/docs`. A interface apresentará o mapeamento interativo dos endpoints expostos no sistema.

### 4.2. Verificação da Interface Web (Frontend)
**Renderização do Client:** Acesse `http://localhost:3000`. O servidor Next.js deve apresentar a interface de login da aplicação corretamente, confirmando a ausência de falhas na porta configurada.

### 4.3. Gerenciador de Banco de Dados (CloudBeaver — Opcional)
**Interface Web do Banco:** Acesse `http://localhost:8978` caso queira inspecionar tabelas e registros do PostgreSQL via navegador.

## 5. Validação de Qualidade e Testes (CI Local)

Para manter a conformidade com a esteira de integração contínua (`.github/workflows/ci.yml`), recomenda-se executar as validações de testes, lint e segurança em ambiente local antes de abrir um Pull Request:

### 5.1. Suíte de Testes e Cobertura do Backend (Pytest + uv)
Execute os testes unitários e de integração do backend (a cobertura mínima exigida na esteira é de 90%):

```bash
docker compose exec -T backend pytest --cov=app --cov-branch --cov-fail-under=90
```

*(Caso execute localmente fora do Docker, a partir de `backend/`: `uv sync --locked` e `uv run pytest`.)*

### 5.2. Análise Estática e Segurança do Backend (Ruff e Bandit)
Assegure a padronização de código e a verificação SAST exigidas para o código Python:

```bash
docker compose exec backend ruff check .
docker compose exec backend ruff format --check .
docker compose exec backend bandit -r app/ -ll -ii
```

*(Fora do Docker, a partir de `backend/`: `uv run ruff check .`, `uv run ruff format --check .` e `uv run bandit -r app/ -ll -ii`.)*

### 5.3. Validação do Frontend (ESLint, TypeScript e Vitest)
A partir da pasta `frontend/` (com Node.js 26+):

```bash
cd frontend
npm ci
npm run lint
npm run typecheck
npm run test:coverage
```

## 6. Manual de Operação Contínua e Manutenção

A tabela a seguir consolida os comandos operacionais fundamentais para a administração dos contêineres e diagnóstico de falhas no ambiente de desenvolvimento:

| Comando Docker Compose | Ação Executada |
|---|---|
| `docker compose logs -f backend` | Exibe o fluxo de logs do backend FastAPI em tempo real, permitindo rastrear transações e potenciais erros HTTP. |
| `docker compose logs -f frontend` | Exibe o fluxo de logs do servidor Next.js em tempo real. |
| `docker compose exec backend alembic upgrade head` | Aplica as migrações pendentes no banco de dados PostgreSQL. |
| `docker compose stop` | Interrompe a execução dos serviços ativos, preservando as instâncias e os dados armazenados. |
| `docker compose start` | Retoma a execução dos serviços previamente interrompidos. |
| `docker compose exec db psql -U postgres -d carteira_estudantil` | Acessa o console interativo do SGBD PostgreSQL diretamente no contêiner do banco de dados. |
| `docker compose down -v` | Remove os contêineres e as redes virtuais, além de destruir permanentemente os volumes de dados (Hard Reset). |

> Para procedimentos de produção (deploy via `docker-compose.prod.yml`), rotina de backup/restauração e rollback, consulte os documentos específicos na pasta `docs/` do repositório (`docs/database-backup.md` e `docs/rollback.md`).
