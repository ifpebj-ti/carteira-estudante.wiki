# 📄 Documento de Arquitetura – Carteira Estudantil Web IFPE

## 1. Introdução

### 1.1 Objetivo
O objetivo deste documento é descrever a arquitetura do sistema de identificação estudantil e controle de acesso do IFPE, baseado em uma abordagem modular com princípios de separação de responsabilidades, independência de sistemas externos e clareza na comunicação entre o cliente e o servidor.

### 1.2 Visão Geral
Este sistema foi projetado para unificar a identificação de todos os estudantes da instituição através de uma carteira digital com QR Code. Ele permite que alunos da categoria "Interno" registrem suas entradas e saídas na portaria, enquanto o CGAE gerencia os cadastros. O backend é desenvolvido em Python (com arquitetura de API RESTful), e o frontend é uma aplicação Web Responsiva, garantindo acesso via navegadores em dispositivos móveis e desktops sem a necessidade de instalação de aplicativos.

## 2. Arquitetura Utilizada

### 2.1 Organização Geral
A aplicação Backend foi projetada sob o padrão de **Monolito Modular**. Isso significa que o sistema é implantado como uma unidade única e coesa (evitando a complexidade desnecessária de microsserviços), mas é estruturado internamente em módulos lógicos isolados por domínio (ex: Autenticação, Gestão de Alunos, Controle de Portaria).

Internamente, cada módulo segue o padrão de **Layered Architecture (Arquitetura em Camadas)**, promovendo a separação de interesses (Separation of Concerns) e facilitando a manutenção e a testabilidade:
* **Controllers / Routers:** Camada de entrada que recebe as requisições HTTP e retorna as respostas.
* **Services:** Camada que concentra as regras de negócio puras (ex: validação de status e categoria do aluno).
* **Repositories:** Camada de persistência, responsável por abstrair a comunicação com o banco de dados.
* **Models / Entities:** Representação estrutural das entidades de domínio e tabelas do banco.

## 3. Componentes Principais

### 3.1 Frontend (Interface Web)
A interface web responsiva foi construída para rodar diretamente nos navegadores, responsável por:
*   Visualização da carteira digital e QR Code pelo estudante.
*   Interface administrativa para o CGAE gerenciar alunos e consultar históricos.
*   Interface do operador de portaria para escanear o QR Code usando a câmera do dispositivo ou leitor USB.
*   Comunicação via API RESTful com o backend.

### 3.2 Backend (API em Python)
A aplicação backend atua como o motor lógico do sistema, utilizando:
*   Rotas (Endpoints) para orquestrar a comunicação entre o frontend e o banco de dados.
*   Lógica de segurança e validação do QR Code em tempo real.
*   Gerenciamento de autenticação de operadores e alunos utilizando tokens (JWT).

### 3.3 Banco de Dados (Relacional)
Base de dados relacional isolada e independente (sem vínculo com o QAcadêmico) que armazena:
*   Usuários do Sistema (CGAE e Portaria).
*   Estudantes (diferenciados pela categoria Geral ou Interno).
*   Registro histórico de movimentações (Entradas e Saídas na portaria).

### 3.4 Sistema de Segurança e Autenticação
Utilizado para garantir o acesso seguro em cada etapa do processo:
*   Geração e validação de JSON Web Tokens (JWT) via `python-jose`.
*   Criptografia de senhas (Hashing) no banco de dados.
*   Criptografia do identificador único (Hash) presente no QR Code para evitar falsificações.

## 4. Diagrama de Contexto

```mermaid
flowchart TD
    A[Estudante] -->|Visualiza Carteira / QR Code| B(Sistema Carteira Estudantil Web)
    C[Operador de Portaria] -->|Escaneia QR Code| B
    D[CGAE] -->|Cadastra Alunos / Consulta Histórico| B

```

### Legenda

* **Estudante:** Acessa o sistema para visualizar ou baixar em PDF sua carteira de identificação.
* **Operador de Portaria:** Escaneia o QR Code e registra entrada ou saída.
* **CGAE:** Gerencia as informações, define a categoria do aluno e audita os registros.
* **Sistema:** Plataforma web central independente.

## 5. Diagrama de Container

```mermaid
flowchart TD
    subgraph Frontend
        A[Interface Web Responsiva]
    end

    subgraph Backend
        B[API RESTful - Python]
        C[Serviço de Autenticação JWT]
        D[Serviço de Validação de Acesso]
    end

    subgraph Infraestrutura
        E[(Banco de Dados Relacional)]
    end

    A -->|Requisições HTTP/JSON| B
    B --> C
    B --> D
    D -->|Consultas e Inserções SQL| E
    C -->|Valida Credenciais| E

```

### Legenda

* **Frontend:** Interface acessível pelos usuários via navegador (celular, tablet, PC).
* **Backend:** Lógica central do sistema desenvolvida em Python.
* **Auth:** Login e segurança via token.
* **Validação:** Serviço que checa se o QR Code é válido e se o aluno é da categoria "Interno".
* **Banco de Dados:** Armazenamento seguro de dados.

## 6. Diagrama de Fluxo de Dados (Exemplo: Leitura na Portaria)

```mermaid
sequenceDiagram
    participant Portaria as Operador (Front)
    participant Controller as Controller (API)
    participant Service as Service
    participant Repo as Repository
    participant DB as Banco de Dados

    Portaria->>Controller: POST /api/movimentacao (Hash do QRCode, Tipo: Entrada)
    Controller->>Service: validarAcesso(hash, tipo)
    Service->>Repo: buscarAlunoPorHash(hash)
    Repo->>DB: SELECT * FROM alunos WHERE qr_code_hash = hash
    DB-->>Repo: Retorna dados do Aluno
    Repo-->>Service: Retorna Aluno
    Service->>Service: Verifica se Aluno.status = Ativo e Categoria = Interno
    Service->>Repo: registrarMovimentacao(aluno_id, tipo)
    Repo->>DB: INSERT INTO movimentacao_portaria
    DB-->>Repo: Confirmação de Inserção
    Repo-->>Service: Sucesso
    Service-->>Controller: Retorna Status 200 OK + Dados do Aluno (Foto, Nome)
    Controller-->>Portaria: Exibe mensagem visual (Tela Verde) e Foto do Aluno

```

## 7. Conclusão

A arquitetura baseada no padrão Cliente-Servidor com uma API RESTful e interface 100% web oferece uma estrutura sólida e organizada para o Sistema da Carteira Estudantil. Com a separação de responsabilidades (Frontend, Backend e Banco de Dados independente) e a utilização do Docker para os ambientes, o sistema garante rapidez na leitura dos códigos na portaria, facilidade de manutenção e segurança adequada das informações.