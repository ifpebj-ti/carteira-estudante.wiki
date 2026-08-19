# 📄 Documento de Modelagem de Dados

## 1. Introdução
Este documento tem como objetivo descrever a modelagem de dados do sistema **Carteira Estudantil Web IFPE**, que fornece identificação digital para todos os estudantes da instituição e gerencia o controle de entrada e saída especificamente para alunos da categoria "interno". A modelagem segue o modelo Entidade-Relacionamento, com mapeamento para banco relacional (PostgreSQL/MySQL).

## 2. Visão Geral do Modelo
O sistema é composto por usuários de diferentes papéis (CGAE, portaria), a base geral de estudantes (diferenciados por categoria) com seus respectivos QR Codes, e os registros de movimentações (entradas e saídas) restritos à portaria do campus. Cada entidade foi modelada com atributos adequados para garantir segurança, rastreabilidade e exclusão lógica.

## 3. Entidades e Atributos

### 3.1 Usuário do Sistema ( Usuario_Sistema )

| Campo | Tipo | Restrições |
|---|---|---|
| id | INT | PK, NOT NULL, AUTO_INCREMENT |
| nome | VARCHAR(100) | NOT NULL |
| login | VARCHAR(50) | UNIQUE, NOT NULL |
| senha_hash | TEXT | NOT NULL |
| perfil | ENUM | ('ADMIN', 'PORTARIA') |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE |
| deleted_at | TIMESTAMP | NULL |

### 3.2 Estudante ( Aluno )

| Campo | Tipo | Restrições |
|---|---|---|
| id | INT | PK, NOT NULL, AUTO_INCREMENT |
| matricula | VARCHAR(20) | UNIQUE, NOT NULL |
| nome_completo | VARCHAR(150) | NOT NULL |
| curso | VARCHAR(100) | NOT NULL |
| categoria | ENUM | ('GERAL', 'INTERNO') DEFAULT 'GERAL' |
| foto_url | VARCHAR(255) | NULL |
| senha_hash | TEXT | NOT NULL |
| qr_code_hash | VARCHAR(255) | UNIQUE, NOT NULL |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP ON UPDATE |
| deleted_at | TIMESTAMP | NULL |

### 3.3 Movimentação da Portaria ( MovimentacaoPortaria )

| Campo | Tipo | Restrições |
|---|---|---|
| id | INT | PK, NOT NULL, AUTO_INCREMENT |
| aluno_id | INT | FK → Aluno(id) |
| usuario_id | INT | FK → Usuario_Sistema(id) |
| tipo | ENUM | ('ENTRADA', 'SAIDA') |
| data_hora | DATETIME | NOT NULL, DEFAULT CURRENT_TIMESTAMP |

## 4. Relacionamentos

* Um Usuário do Sistema (operador) registra várias Movimentações na Portaria.
* Uma Movimentação na Portaria é registrada por apenas um Usuário do Sistema.
* Um Aluno (da categoria INTERNO) realiza várias Movimentações na Portaria.
* Uma Movimentação na Portaria pertence a apenas um Aluno.

## 5. Diagrama ER

```mermaid
erDiagram
    Usuario_Sistema {
        INT id PK
        VARCHAR(100) nome
        VARCHAR(50) login
        TEXT senha_hash
        ENUM perfil
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP deleted_at
    }

    Aluno {
        INT id PK
        VARCHAR(20) matricula
        VARCHAR(150) nome_completo
        VARCHAR(100) curso
        ENUM categoria
        VARCHAR(255) foto_url
        TEXT senha_hash
        VARCHAR(255) qr_code_hash
        TIMESTAMP created_at
        TIMESTAMP updated_at
        TIMESTAMP deleted_at
    }

    MovimentacaoPortaria {
        INT id PK
        INT aluno_id FK
        INT usuario_id FK
        ENUM tipo
        DATETIME data_hora
    }

    Usuario_Sistema ||--o{ MovimentacaoPortaria : "registra"
    Aluno ||--o{ MovimentacaoPortaria : "realiza"
```

## 6. Restrições de Integridade

* **Integridade de Domínio:**
  * `tipo` da movimentação limitado a ('ENTRADA', 'SAIDA').
  * `categoria` do aluno limitada a ('GERAL', 'INTERNO').
  * `perfil` do usuário limitado a ('ADMIN', 'PORTARIA').

* **Integridade Referencial:**
  * Exclusão de aluno/usuário do sistema apenas de forma lógica (`deleted_at`) para não quebrar dependências de histórico de movimentação.
  * O registro de uma movimentação exige vínculo obrigatório com um aluno e um usuário do sistema.
  * Apenas alunos com a categoria `INTERNO` podem gerar registros na tabela de MovimentacaoPortaria (Regra de Negócio tratada pela aplicação).

* **Integridade de Entidade:**
  * `matricula` do aluno e `login` do usuário devem ser únicos.
  * `qr_code_hash` deve ser único como identificador exclusivo de cada estudante.

## 7. Considerações Finais

A modelagem de dados foi construída visando unificar a identificação de todos os alunos do IFPE, utilizando a coluna `categoria` para segmentar permissões. Isso garante escalabilidade para o projeto, permitindo que a carteira seja útil para todo o corpo discente, enquanto o registro contínuo de acessos fica restrito aos internos. A utilização de chaves estrangeiras garante o histórico confiável de movimentações, e o uso de soft delete assegura a integridade de dados para futuras auditorias do CGAE.