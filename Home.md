# Wiki — Carteira do Estudante Digital (IFPE Campus Belo Jardim)

Bem-vindo à documentação oficial do sistema **Carteira do Estudante Digital** do **IFPE Campus Belo Jardim** — solução web e mobile-first para identificação institucional e controle de entrada e saída na portaria do campus.

---

## 📚 Índice da Wiki

### Visão de Produto e Negócio
- [[Documento de Visão|Documento-de-Visao]] — Problema, contexto, stakeholders, escopo operacional atual (Unidade 2), restrições e critérios de sucesso.
- [[Análise de Concorrência|Analise-de-Concorrencia]] — Comparativo com soluções similares e diferenciais entregues pelo sistema.
- [[Manual de Uso|Manual-de-Uso]] — Perfis de usuário, fluxos completos (Titular, Porteiro e Administrador) e limitações conhecidas.

### Arquitetura, Dados e Operação
- [[Documento de Arquitetura|Documento-de-Arquitetura]] — Stack tecnológica atual (`Next.js`, `FastAPI`, `PostgreSQL`, `uv`, `Docker`), módulos, fluxo de dados e integrações.
- [[Documento de Modelagem de Dados|Documento-de-Modelagem-de-Dados]] — Modelo entidade-relacionamento (`pessoas`, `usuarios_sistema`, `movimentacoes`), enums e migrações via Alembic.
- [[Guia de Execução, Configuração e Operação]] — Passo a passo para subir o ambiente local e de produção via Docker Compose, migrações, seed e testes.
- [[Observabilidade e Monitoramento|Observabilidade-e-Monitoramento]] — Stack em produção na VM Oracle Cloud (**Glances**, **Dozzle** e **Dockge**) e justificativa técnica sobre tracing distribuído.

### Segurança e Qualidade
- [[Guia de Segurança e Privacidade|Guia-de-Segurança-e-Privacidade]] — Inventário de dados pessoais (PII), perfis de acesso (RBAC), minimização, proteção anti-IDOR e diretrizes de conformidade com a LGPD.
- [[Documento de Modelagem de Ameaças|Documento-de-Modelagem-de-Ameaças]] — Modelagem automatizada com **OWASP pytm**, ativos críticos, ameaças STRIDE e mitigações implementadas.
- [[Guia de Boas Práticas de Desenvolvimento Seguro|Guia-de-Boas-Práticas-de-Desenvolvimento-Seguro]] — Diretrizes de autenticação, autorização (RBAC), validação de inputs/uploads, segredos, logs, dependências e ferramentas (`Ruff`, `Bandit`, `Trivy`, `OWASP ZAP`).
- [[Estratégia de Testes|Estrategia-de-Testes]] — Pirâmide de testes, cobertura mínima (>90%), critérios pré-PR e execução com `Pytest` e `Vitest`.

---

## 🔗 Documentos Versionados no Repositório (`docs/` e ADRs)

Além da Wiki, os relatórios operacionais, regras de governança e decisões arquiteturais estão versionados diretamente na branch `main`:

| Documento | Descrição | Link |
| :--- | :--- | :--- |
| **ADRs (Decisões Arquiteturais)** | Registros numerados (`ADR-0001` a `ADR-0007`) | [`docs/adr/README.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/adr/README.md) |
| **Relatório de Testes de Carga (k6)** | Ensaios de 100 VUs e 1.000 VUs, análise de gargalos e recomendações | [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md) |
| **Backup e Restauração** | Rotina automatizada (`backup_db.py`), retenção, upload S3/OCI e `pg_restore` | [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md) |
| **Procedimento de Rollback** | Rollback automático na pipeline e rollback manual via SSH/Compose | [`docs/rollback.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/rollback.md) |
| **Proteção da Branch `main`** | Regras de PR, peer review e checks bloqueantes da CI | [`docs/branch-protection.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/branch-protection.md) |
| **Changelog** | Histórico automatizado de releases SemVer | [`CHANGELOG.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/CHANGELOG.md) |

---

## 🚀 Links Rápidos do Projeto

- **Repositório:** [ifpebj-ti/carteira-estudante](https://github.com/ifpebj-ti/carteira-estudante)
- **GitHub Projects:** [Backlog e Sprints](https://github.com/ifpebj-ti/carteira-estudante/projects)
- **Protótipos das Telas:** [Visily](https://app.visily.ai/projects/9cf09f6d-b7e1-4075-84bd-d1164532fd8b/boards/2696481)
- **Sprint Report:** [Canva](https://www.canva.com/design/DAHRXVlkBac/6a_kkPh-dPgYU30oEOfxBA/edit)
