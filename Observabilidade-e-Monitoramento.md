# Observabilidade e Monitoramento

Este documento descreve a stack de observabilidade e gerenciamento implantada na VM de produção (Oracle Cloud IaaS) para atender aos requisitos operacionais da **Unidade 2**.

---

## 1. Visão Geral da Stack em Produção

| Ferramenta | Função Principal | O que atende no projeto |
| :--- | :--- | :--- |
| **Glances** | Monitoramento de métricas de sistema e contêineres | Acompanhamento de CPU, memória RAM, uso de disco, I/O e tráfego de rede da VM e dos contêineres em execução. |
| **Dozzle** | Visualizador de logs de contêineres Docker em tempo real | Inspeção centralizada e busca rápida nos logs de `carteira_backend_prod`, `carteira_frontend_prod`, `carteira_db_prod` e serviços auxiliares sem acesso direto via terminal. |
| **Dockge** | Gerenciamento visual de stacks Docker Compose | Visualização do status dos contêineres, reinício controlado de serviços, inspeção de `docker-compose.prod.yml` e operação simplificada da VM. |

---

## 2. Cobertura dos Requisitos da Unidade 2

- **Métricas da VM e dos contêineres (CPU, memória, disco e rede):** atendidas via **Glances** rodando na VM Oracle Cloud.
- **Logs da aplicação:** atendidos via **Dozzle**, exibindo os fluxos `stdout`/`stderr` dos contêineres (`backend`, `frontend`, `db`) em tempo real.
- **Plataforma de gerenciamento de contêineres:** atendida via **Dockge** (equivalente previsto no documento de entregas junto a Portainer/Dockhand).
- **Verificação de saúde da aplicação:** endpoint `GET /health` no backend validando conectividade com o PostgreSQL (`SELECT 1`), usado também na validação automática pós-deploy e rollback (`docs/rollback.md`).

---

## 3. Posicionamento sobre Tracing Distribuído

Conforme previsto no documento de entregas da disciplina (*"traces da aplicação, quando possível"*), **o tracing distribuído (ex.: OpenTelemetry / Grafana Tempo) não foi adotado nesta etapa**.

### Motivo da decisão
1. **Opcionalidade explícita para o escopo da disciplina** diante do orçamento de recursos de CPU e memória da VM gratuita na Oracle Cloud (Free Tier).
2. **Priorização de disponibilidade e baixo overhead:** manter **Glances** + **Dozzle** + **Dockge** garante métricas de infraestrutura, logs em tempo real e gerenciamento operacional com consumo mínimo de memória, preservando recursos para o PostgreSQL, FastAPI e Next.js.
3. **Diagnóstico de gargalos complementado por testes de carga:** os pontos de contenção e latência por endpoint foram mapeados com **Grafana k6** e registrados em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md).

---

## 4. Referências Operacionais

- **Backup e Restauração do PostgreSQL:** [`docs/database-backup.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/database-backup.md)
- **Rollback Automático e Manual:** [`docs/rollback.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/rollback.md)
- **Relatório de Testes de Carga (k6):** [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md)
