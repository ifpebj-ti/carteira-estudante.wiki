# Guia de Execução, Configuração e Operação

Este documento define o procedimento operacional padrão (POP) para o provisionamento local e para a operação/deploy em produção na VM da Oracle Cloud do sistema **Carteira Estudantil Web IFPE**. A arquitetura adota conteinerização completa para garantir paridade entre desenvolvimento e produção, com imagens versionadas e implantação automatizada.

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

# Autenticação JWT, Proxy e OAuth2 Google (OAuth opcional em dev local)
SECRET_KEY=gerar_uma_chave_aleatoria_em_producao
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
TRUSTED_PROXY_HOSTS=127.0.0.1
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

# Observabilidade e Plataforma de Gerenciamento na VM (opcionais)
LOG_FORMAT=json
OTEL_SERVICE_NAME=carteira-estudante-backend
OTEL_EXPORTER_OTLP_ENDPOINT=
DOCKGE_PORT=5001
DOCKGE_STACKS_DIR=/opt/stacks

# Recuperação de senha e SMTP (opcionais em dev; SMTP real exigido para envio em produção)
PASSWORD_RESET_EXPIRE_MINUTES=30
SMTP_HOST=
SMTP_PORT=587
SMTP_USERNAME=
SMTP_PASSWORD=
SMTP_FROM_EMAIL=noreply@belojardim.ifpe.edu.br
SMTP_USE_TLS=true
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
**Health Check de Integração:** Acesse `http://localhost:8000/health`. A resposta sanitizada confirma a comunicação do FastAPI com o PostgreSQL (`SELECT 1`):
```json
{
  "status": "ok"
}
```
**Documentação da API (Swagger UI):** Acesse `http://localhost:8000/docs` em ambiente de desenvolvimento (`ENVIRONMENT=development`). Em produção (`ENVIRONMENT=production`), `/docs`, `/redoc` e `/openapi.json` ficam desabilitados por hardening de superfície.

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

> Para procedimentos detalhados de backup/restauração e rollback, consulte [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md) e [`docs/rollback.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/rollback.md).

---

## 7. Operação e Deploy em Produção na VM (Oracle Cloud IaaS)

Em produção, o sistema executa em uma instância **VM na Oracle Cloud** utilizando o manifesto [`docker-compose.prod.yml`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docker-compose.prod.yml), com imagens publicadas no **GHCR** (`ghcr.io/ifpebj-ti/carteira-backend:${IMAGE_TAG}` e `ghcr.io/ifpebj-ti/carteira-frontend:${IMAGE_TAG}`).

### 7.1 Topologia de Serviços e Segurança de Rede na VM
- **Aplicação (`docker-compose.prod.yml`):**
  - `carteira_db_prod` (`postgres:15-alpine`): volume persistente `postgres_data_prod`, **sem exposição de porta pública** no host.
  - `carteira_backend_prod`: `ENVIRONMENT=production`, vinculado apenas em `127.0.0.1:8000:8000`.
  - `carteira_frontend_prod`: vinculado apenas em `127.0.0.1:3000:3000`.
- **Proxy Reverso e SSL/TLS:** o tráfego externo HTTPS (`api.carteira-ifpebj.me` / domínio da aplicação) é gerenciado na VM via **Nginx Proxy Manager (baseado em OpenResty / Nginx)** com certificados Let's Encrypt e **Access Lists**, mantendo paridade com as regras versionadas em [`infra/openresty/api.carteira-ifpebj.me.conf`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/infra/openresty/api.carteira-ifpebj.me.conf) (e configuração equivalente em [`infra/caddy/Caddyfile`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/infra/caddy/Caddyfile)).
  - O proxy encaminha `X-Forwarded-For`, `X-Forwarded-Proto` e `X-Request-ID` validados pelo backend conforme `TRUSTED_PROXY_HOSTS`.
  - O endpoint `/metrics` do Prometheus é **bloqueado externamente com HTTP `403 Forbidden`**, permitindo raspagem apenas pela rede interna/loopback.

### 7.2 Deploy Automatizado via CI/CD (`deploy-prod`)
Após a aprovação dos checks e publicação das imagens multi-arquitetura (`linux/amd64`, `linux/arm64`) em `.github/workflows/ci.yml`, o job `deploy-prod` conecta-se via SSH (`appleboy/ssh-action`) em `~/carteira-estudante` na VM e executa:
1. Lê a tag anterior em `.last_deployed_tag` (`PREVIOUS_TAG`).
2. Executa `docker compose -f docker-compose.prod.yml pull` e `up -d --remove-orphans` com `IMAGE_TAG`.
3. Aplica migrações com `docker compose -f docker-compose.prod.yml exec -T backend alembic upgrade head` (se falhar, aciona rollback imediato para `PREVIOUS_TAG`).
4. Executa healthcheck por até 15 tentativas (`http://localhost:8000/health` retornando `"status":"ok"` e `http://localhost:3000`).
5. Em caso de sucesso, grava a nova tag em `.last_deployed_tag` e limpa imagens antigas (`docker image prune -f`); em caso de falha, restaura automaticamente `PREVIOUS_TAG`.

### 7.3 Plataforma de Gerenciamento e Stack de Observabilidade na VM
As ferramentas auxiliares da VM rodam vinculadas à interface de loopback (`127.0.0.1`, acessíveis via **túnel SSH**) ou expostas de forma restrita atrás de **Access List no Nginx Proxy Manager** (autenticação/IP autorizado):

- **Gerenciamento de Stacks (`docker-compose.infra.yml`):** **Dockge** (`carteira_dockge`) na porta `127.0.0.1:5001` (configurável por `DOCKGE_PORT` e `DOCKGE_STACKS_DIR`).
  ```bash
  sudo docker compose -f docker-compose.infra.yml up -d
  ```
  **Acesso seguro via Túnel SSH (alternativa ao acesso via Access List do NPM):**
  ```bash
  ssh -N -L 5001:127.0.0.1:5001 <ORACLE_USERNAME>@<ORACLE_HOST>
  ```
  Após abrir o túnel, acesse **`http://127.0.0.1:5001`** no navegador local sem expor a porta `5001` à internet pública.
- **Monitoramento e Logs (`docker-compose.observability.yml`):**
  - **Glances** (`carteira_glances`, `network_mode: host`): métricas de CPU, memória, disco, rede e contêineres da VM.
  - **Dozzle** (`carteira_dozzle`, `127.0.0.1:8080`): visualização de logs dos contêineres em tempo real (acessível via **Access List no NPM** ou via túnel SSH com `ssh -N -L 8080:127.0.0.1:8080 <ORACLE_USERNAME>@<ORACLE_HOST>`).
  ```bash
  sudo docker compose -f docker-compose.observability.yml up -d
  ```
- **Telemetria na API (`backend/app/core/observability.py`):** métricas Prometheus em `/metrics`, logs HTTP estruturados em JSON (`LOG_FORMAT=json` com `X-Request-ID`) e exportação OTLP opcional quando `OTEL_EXPORTER_OTLP_ENDPOINT` estiver configurado.

### 7.4 Comandos Rápidos de Operação Manual na VM (SSH)

```bash
cd ~/carteira-estudante

# 1. Verificar versão atualmente implantada e status dos contêineres
cat .last_deployed_tag
sudo docker compose -f docker-compose.prod.yml ps

# 2. Subir ou atualizar manualmente para uma tag específica (ex.: 0.15.0)
export IMAGE_TAG="v0.17.0"
sudo IMAGE_TAG="${IMAGE_TAG}" docker compose -f docker-compose.prod.yml pull
sudo IMAGE_TAG="${IMAGE_TAG}" docker compose -f docker-compose.prod.yml up -d
sudo IMAGE_TAG="${IMAGE_TAG}" docker compose -f docker-compose.prod.yml exec -T backend alembic upgrade head

# 3. Validar saúde após operação manual
curl -fsS http://localhost:8000/health
curl -I http://localhost:3000

# 4. Rollback manual para a última tag estável registrada
PREVIOUS_TAG="$(cat .last_deployed_tag)"
sudo IMAGE_TAG="${PREVIOUS_TAG}" docker compose -f docker-compose.prod.yml pull
sudo IMAGE_TAG="${PREVIOUS_TAG}" docker compose -f docker-compose.prod.yml up -d
```

> Para detalhes de restauração de backups e evidências de rollback testado em homologação, consulte [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md) e [`docs/rollback.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/rollback.md).
