# 🛡️ Modelagem de Ameaças - Carteira do Estudante IFPE

**Equipe:** Gustavo Beserra, Gustavo Nogueira, Julio César  
**Ferramenta de Modelagem:** OWASP Threat Dragon  
**Metodologia:** STRIDE e DREAD  

---

## 1. Arquitetura e Fluxo de Dados (DFD)

Abaixo está a representação visual da arquitetura do sistema e os limites de confiança estabelecidos. A separação entre o ambiente público e interno garante uma visão clara de onde aplicar os controles de segurança.

```mermaid
flowchart LR
    %% Definindo as classes de estilo para combinar com o Threat Dragon
    classDef actor fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef process fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px;
    classDef store fill:#fff9c4,stroke:#fbc02d,stroke-width:2px;
    classDef boundary fill:none,stroke:#d32f2f,stroke-width:2px,stroke-dasharray: 5 5;

    %% Elementos
    User((Estudante)):::actor
    App(Carteira do Estudante
Interface Web/App):::process

    subgraph TrustBoundary [Trust Boundary - Rede Interna]
        API(API Backend):::process
        DB[(Banco de Dados PostgreSQL)]:::store
    end

    %% Fluxos
    User -- Interação do Usuário --> App
    App -- Requisição de Login e
Geração de QR Code
(HTTPS) --> API
    API -- Consultas SQL e
Registros --> DB

    %% Estilizando o subgraph
    class TrustBoundary boundary;
```

---

## 2. Análise de Ameaças (STRIDE e OWASP Top 10)

As ameaças foram classificadas conforme a metodologia **STRIDE**, e mapeadas com o **OWASP Top 10 (2021)** para alinhamento com os padrões de mercado:

| Ameaça STRIDE | Descrição | OWASP Top 10 (2021) |
|---------------|-----------|----------------------|
| **Spoofing** | Falsificação de identidade e roubo de sessão. | A07: Identification and Authentication Failures |
| **Tampering** | Interceptação ou injeção de dados maliciosos. | A03: Injection / A08: Software and Data Integrity Failures |
| **Repudiation** | Negação da autoria de ações críticas. | A09: Security Logging and Monitoring Failures |
| **Information Disclosure** | Vazamento de dados confidenciais. | A01: Broken Access Control |
| **Denial of Service (DoS)** | Sobrecarga e indisponibilidade do sistema. | Relacionado a falhas de arquitetura e rate limiting |
| **Elevation of Privilege** | Acesso indevido a funções restritas. | A01: Broken Access Control |

---

## 3. Ameaças Identificadas e Avaliação de Risco (DREAD)

As ameaças abaixo refletem o modelo gerado no OWASP Threat Dragon. A avaliação **DREAD** utiliza notas de 1 a 10 (Damage, Reproducibility, Exploitability, Affected Users, Discoverability) para obter a média de risco, acompanhando o Score gerado pela ferramenta.

| Componente / Fluxo | Ameaça | D | R | E | A | D | Média | Severidade | Status |
|---|---|---|---|---|---|---|---|---|---|
| **Frontend** | Spoofing (Roubo de Identidade) | 8 | 7 | 6 | 9 | 5 | **7.0** | Alta (Score: 12) | 🔴 Aberto |
| **App ↔ API** | Tampering (Adulteração na Rede) | 7 | 5 | 5 | 8 | 5 | **6.0** | Média (Score: 8) | 🔴 Aberto |
| **API Backend** | DoS (Queda do Serviço) | 8 | 8 | 7 | 10 | 7 | **8.0** | Alta (Score: 12) | 🔴 Aberto |
| **API Backend** | Elevation of Privilege (Privilégio Forçado) | 9 | 6 | 5 | 8 | 5 | **6.6** | Alta (Score: 10) | 🔴 Aberto |
| **API Backend** | Repudiation (Falta de Rastreabilidade) | 6 | 6 | 5 | 5 | 5 | **5.4** | Média (Score: 9) | 🔴 Aberto |
| **API ↔ Banco** | Tampering (SQL Injection) | 10 | 8 | 7 | 10 | 7 | **8.4** | Alta (Score: 15) | 🔴 Aberto |
| **Banco (PostgreSQL)**| Info. Disclosure (Vazamento de Dados) | 8 | 3 | 3 | 8 | 3 | **5.0** | Baixa (Score: 5) | ✅ Mitigado |

---

## 4. Recomendações de Mitigação (Implementação)

Para garantir a segurança sem o uso de ferramentas de ORM e com foco em alta performance na API, adotaremos as seguintes práticas de código no ecossistema Python (FastAPI):

### 4.1. Proteção contra SQL Injection (Tampering)
Como o projeto utiliza PostgreSQL puro, é **obrigatório** o uso de queries parametrizadas. Exemplo utilizando `asyncpg`:

```python
# ❌ INCORRETO (Vulnerável a SQL Injection)
# query = f"SELECT * FROM alunos WHERE matricula = '{matricula_input}'"
# await conn.execute(query)

# ✅ CORRETO (Query Parametrizada via asyncpg)
query = "SELECT * FROM alunos WHERE matricula = $1"
aluno = await conn.fetchrow(query, matricula_input)
```

### 4.2. Proteção contra Denial of Service (DoS)
Implementação de Rate Limiting nos endpoints da API utilizando a biblioteca `slowapi`:

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.util import get_remote_address
from fastapi import FastAPI, Request

limiter = Limiter(key_func=get_remote_address)
app = FastAPI()
app.state.limiter = limiter
app.add_exception_handler(429, _rate_limit_exceeded_handler)

@app.get("/api/gerar-carteira")
@limiter.limit("5/minute") # Limita a requisições abusivas
async def gerar_carteira(request: Request):
    return {"status": "sucesso"}
```

---

## 5. Tecnologias e Ferramentas de Segurança

| Tecnologia/Ferramenta | Tipo | Uso / Justificativa |
|---|---|---|
| **FastAPI** | Backend Framework | Alta performance e suporte assíncrono. |
| **PostgreSQL** | Banco de Dados | Consultas nativas otimizadas (sem ORM). |
| **OWASP Threat Dragon** | Modelagem (STRIDE) | Construção do DFD e mapeamento de ameaças. |
| **Slowapi** | Proteção (Rate Limit) | Mitigação de ataques de negação de serviço. |