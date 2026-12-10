# Documento de Visão do Projeto

Este documento consolida o problema, o contexto, os stakeholders, os objetivos, o escopo e os critérios de sucesso do sistema **Carteira do Estudante Digital — IFPE Campus Belo Jardim**, refletindo o estágio operacional atual na **Unidade 2**.

---

## 1. Problema e Contexto

No **IFPE Campus Belo Jardim**, o controle de entrada e saída na portaria — especialmente de estudantes internos e membros da comunidade acadêmica — dependia de registros manuais em listas físicas ou conferência analógica, gerando lentidão em horários de pico, risco de inconsistência cadastral e dificuldade de auditoria histórica.

O projeto **Carteira do Estudante Digital** substitui esse processo analógico por uma plataforma web e mobile-first integrada ao controle de acesso na portaria do campus, com emissão de credencial digital protegida por **QR Code dinâmico assinado** e painel administrativo para gestão e auditoria.

---

## 2. Stakeholders

| Stakeholder | Papel / Interesse no Sistema |
| :--- | :--- |
| **Estudantes (internos e externos), Professores, Servidores e Coordenação** | Titulares da carteira digital; utilizam o sistema para identificação rápida no campus, envio de foto e acompanhamento de seus acessos. |
| **Equipe da Portaria (Porteiros)** | Operam o leitor de QR Code em dispositivos móveis/web para liberar e registrar entradas e saídas em tempo real. |
| **Administração / Coordenação / TI do Campus** | Gerenciam o cadastro institucional (importação em lote e edição), monitoram movimentações e auditam acessos. |
| **Professores Avaliadores (7º Período)** | Acompanham as entregas das disciplinas integradas (Redes, Engenharia de Software e Segurança de Sistemas). |
| **Equipe de Desenvolvimento** | Responsável pela engenharia, segurança, infraestrutura em nuvem e operação contínua do sistema. |

---

## 3. Objetivos do Projeto

1. **Digitalizar a identificação institucional** de discentes e servidores do IFPE Belo Jardim com foto validada e status em tempo real.
2. **Automatizar e agilizar o registro de entrada e saída na portaria**, substituindo controles manuais por leitura óptica de QR Code dinâmico.
3. **Garantir segurança e rastreabilidade**, impedindo clonagem por captura de tela (QR JWT com expiração curta), aplicando controle de acesso por perfil (RBAC) e mantendo histórico auditável.
4. **Entregar sistema implantado e operável em produção**, conteinerizado, com CI/CD automatizado, cobertura de testes, observabilidade e documentação viva.

---

## 4. Escopo Atual (Unidade 2 — Em Operação)

### Funcionalidades Entregues e Integradas
- **Autenticação Híbrida e RBAC:** login unificado (matrícula/e-mail/login + senha) e Google OAuth2 institucional para operadores, com sessão via cookie `HttpOnly` e isolamento por perfil (`Titular`, `PORTEIRO`, `ADMIN`).
- **Carteira Digital (`/mobile/aluno`):** exibição da credencial com vínculo institucional, status ativo/inativo, QR Code dinâmico assinado por JWT (renovado automaticamente a cada `180s`), modal de ampliação, histórico recente e upload de foto com validação e armazenamento em OCI Object Storage (com fallback local).
- **Leitor da Portaria (`/mobile/leitor`):** leitor de QR Code via câmera no navegador usando `zxing_reader.wasm` local (sem dependência de CDN), debounce anti-duplicidade, registro automático de `ENTRADA`/`SAIDA` (incluindo regra de residentes internos `is_interno`) e histórico dos últimos registros.
- **Painel Administrativo (`/admin`):** dashboard de métricas diárias, gestão de alunos com busca/paginação, importação em lote de planilhas (`.csv` na UI; `.csv`, `.xlsx` e `.parquet` na API com Polars), edição cadastral, detalhes individuais e auditoria de movimentações.
- **Infraestrutura, Segurança e Qualidade:** aplicação conteinerizada rodando em VM IaaS na Oracle Cloud com proxy reverso/HTTPS, pipeline CI/CD multi-arquitetura (`amd64`/`arm64`) com Ruff, Bandit, ESLint, `tsc --strict`, Pytest (>90% cobertura), Vitest (>99% cobertura), Trivy, OWASP ZAP, OWASP pytm, backups automatizados (`backup_db.py`), observabilidade (Glances, Dozzle, Dockge) e testes de carga com Grafana k6.

> **Ajuste de Escopo Realizado:** O escopo inicial que mencionava controle de refeitório foi removido na refatoração do modelo de dados (migração `df757df5473e`), consolidando o sistema exclusivamente no controle de acesso da **Portaria** do campus.

### Evoluções Mapeadas (Pós-Unidade 2 / Melhorias Futuras)
- Fluxo de troca ativa e recuperação de senha pelo usuário.
- Otimização de concorrência do backend (`AsyncSession` e rate limiting no login, conforme relatório `k6`) e eliminação de consultas N+1 no painel administrativo.
- Exportação de relatórios PDF/CSV pela UI administrativa, edição completa de vínculos/status na interface e modo offline com cache assinado.

---

## 5. Restrições e Premissas

- Execução de leitura de câmera em produção exige **HTTPS** válido (restrição nativa da API `MediaDevices` dos navegadores).
- Operação em VM gratuita da **Oracle Cloud Free Tier**, exigindo uso enxuto de memória/CPU nas stacks de aplicação e observabilidade.
- Tratamento de dados pessoais e acadêmicos (CPF, matrícula, e-mail, foto) em conformidade com boas práticas da **LGPD**.

---

## 6. Critérios de Sucesso

- Fluxo ponta a ponta demonstrável em produção (Titular gera QR dinâmico → Porteiro valida na câmera → Movimentação aparece na auditoria do Admin).
- Cobertura de testes acima de **90%** no backend e suíte automatizada aprovada no frontend, com **0 vulnerabilidades críticas** no Trivy, Dependabot e OWASP ZAP.
- Sistema implantado, acessível via domínio com HTTPS, monitorado (Glances/Dozzle/Dockge) e com procedimentos documentados de backup, rollback e teste de carga.
