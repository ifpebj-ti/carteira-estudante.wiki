# Guia de Execução, Configuração e Operação – Carteira Estudantil Web

Este documento define o procedimento operacional padrão (POP) para o provisionamento e execução local do ecossistema da Carteira Estudantil Web IFPE. A arquitetura adota a conteinerização completa da aplicação para garantir o princípio de paridade entre desenvolvimento e produção, assegurando a padronização e reprodutibilidade do ambiente de forma isolada.

## 1. Requisitos de Infraestrutura

Para garantir a orquestração adequada dos serviços e evitar conflitos de dependências, o sistema operacional do desenvolvedor deve possuir as seguintes ferramentas instaladas:

* **Git:** Versão 2.30 ou superior.
* **Docker Engine:** Versão 20.10 ou superior.
* **Docker Compose:** Versão V2.
* *Observação para sistemas Windows:* É estritamente recomendado o uso do Docker Desktop configurado com o backend WSL2 (Windows Subsystem for Linux) para otimizar o desempenho de I/O na montagem de volumes do banco de dados.

## 2. Preparação do Ambiente e Credenciais

### 2.1. Clonagem do Repositório
Realize o clone do repositório oficial da instituição e acesse o diretório raiz:

```bash
git clone [https://github.com/ifpebj-ti/carteira-estudante.git](https://github.com/ifpebj-ti/carteira-estudante.git)
cd carteira-estudante
```

### 2.2. Mapeamento de Variáveis de Ambiente (.env)
Em conformidade com as diretrizes de governança e práticas de segurança do projeto, credenciais e dados sensíveis não devem ser mantidos no código-fonte. Crie um arquivo nomeado `.env` na raiz do repositório e defina os parâmetros a seguir. O Docker Compose injetará estas variáveis de forma dinâmica nos respectivos contêineres:

```text
# Infraestrutura: Banco de Dados (PostgreSQL)
POSTGRES_USER=postgres
POSTGRES_PASSWORD=ifpe123
POSTGRES_DB=carteira_estudantil
POSTGRES_PORT=5432

# Backend: API FastAPI
DATABASE_URL=postgresql://postgres:ifpe123@db:5432/carteira_estudantil
ENVIRONMENT=development
API_PORT=8000

# Frontend: Next.js
NEXT_PUBLIC_API_URL=http://localhost:8000
PORT=3000
```

## 3. Orquestração e Deploy Local

Para provisionar a infraestrutura completa, execute o comando abaixo a partir do diretório raiz do projeto, onde o arquivo `docker-compose.yml` está alocado:

```bash
docker compose up --build -d
```

* `--build`: Determina a reconstrução das imagens (`backend/Dockerfile` e `frontend/Dockerfile`), assegurando a aplicação das definições mais recentes listadas nos arquivos de dependências.
* `-d` (Detached mode): Executa os processos em segundo plano, liberando o terminal.

## 4. Auditoria de Serviços e Health Checks

A inicialização e configuração do ciclo de vida dos contêineres exigirá um breve período durante a primeira execução. Para validar a integridade operacional da arquitetura, proceda com as seguintes verificações nos respectivos endereços:

### 4.1. Verificação da API e Banco de Dados (Backend)
**Health Check de Integração:** Acesse `http://localhost:8000/health`. A resposta deve validar o tráfego HTTP e a comunicação ativa do SQLAlchemy com o PostgreSQL:
```json
{
  "status": "ok",
  "database": "connected"
}
```
**Documentação da API (Swagger UI):** Acesse `http://localhost:8000/docs`. A interface apresentará o mapeamento interativo dos endpoints expostos no sistema.

### 4.2. Verificação da Interface Web (Frontend)
**Renderização do Client:** Acesse `http://localhost:3000`. O servidor Next.js deve apresentar a interface da aplicação corretamente, confirmando a ausência de falhas na porta configurada.

## 5. Validação de Qualidade e Testes (CI Local)

Para o cumprimento integral do Marco de Entrega estipulado para a Unidade 1, o código deve ser submetido a testes e análise estática de qualidade. Recomenda-se executar as validações correspondentes à esteira de integração contínua em ambiente local:

### 5.1. Suíte de Testes (Pytest)
Execute os testes unitários do backend para garantir a consistência das regras de negócio e da infraestrutura de comunicação:

```bash
docker compose exec api pytest -v
```

### 5.2. Análise Estática (Linting)
Assegure a formatação padronizada e as métricas estruturais exigidas para o código-fonte:

```bash
docker compose exec api flake8 app/
```

## 6. Manual de Operação Contínua e Manutenção

A tabela a seguir consolida os comandos operacionais fundamentais para a administração dos contêineres e diagnóstico de falhas no ambiente de desenvolvimento:

| Comando Docker Compose | Ação Executada |
|---|---|
| `docker compose logs -f api` | Exibe o fluxo de logs do backend em tempo real, permitindo rastrear transações e potenciais erros HTTP. |
| `docker compose stop` | Interrompe a execução dos serviços ativos, preservando as instâncias e os dados armazenados. |
| `docker compose start` | Retoma a execução dos serviços previamente interrompidos. |
| `docker compose exec db psql -U postgres -d carteira_estudantil` | Acessa o console interativo do SGBD PostgreSQL diretamente no contêiner do banco de dados. |
| `docker compose down -v` | Remove os contêineres e as redes virtuais, além de destruir permanentemente os volumes de dados (Hard Reset). |