# Análise de Concorrência

Este documento compara o sistema **Carteira do Estudante Digital (IFPE Campus Belo Jardim)** com soluções similares utilizadas em instituições de ensino e eventos, destacando os diferenciais já entregues e operacionais nesta etapa da **Unidade 2**.

---

## 1. Soluções Similares Avaliadas

| Solução | Descrição Resumida | Pontos Fortes | Limitações para o Contexto do IFPE Belo Jardim |
| :--- | :--- | :--- | :--- |
| **Controle Manual / Planilhas e Crachás Físicos** | Conferência visual de listas impressas ou carteirinhas plásticas na portaria. | Baixo custo inicial; dispensa dispositivo eletrônico. | Sem registro automático de horários, vulnerável a falsificação/empréstimo, filas na portaria e retrabalho na auditoria. |
| **Carteirinha Estudantil Tradicional (DNE / UNE / CIE)** | Documento padronizado físico ou app de meia-entrada estudantil. | Reconhecimento nacional para benefícios culturais/transporte. | Não integra com a base acadêmica do campus, não controla entrada/saída de internos na portaria e possui custo de emissão por estudante. |
| **Sistemas Comerciais de Catraca Biométrica / RFID** | Hardware proprietário (catracas físicas, cartões RFID ou biometria) integrado a ERP escolar. | Alta velocidade em portarias com infraestrutura elétrica e física dedicada. | Alto custo de aquisição/manutenção de catracas e cartões, dependência de fornecedor (*vendor lock-in*) e baixa flexibilidade para customização institucional. |
| **Aplicativos Nativos Fechados de Gestão Acadêmica** | Módulos de carteira digital embutidos em sistemas acadêmicos proprietários. | Integração nativa com o ERP educacional contratado. | Exigem instalação de app nativo nas lojas (Android/iOS), raramente oferecem leitor web instantâneo para a portaria e têm pouca transparência de segurança/código. |

---

## 2. Comparativo Direto com a Solução Entregue (Unidade 2)

| Critério | Controle Manual | Catracas / RFID Proprietários | Apps Nativos Fechados | **Carteira do Estudante IFPE** *(Estado Atual)* |
| :--- | :---: | :---: | :---: | :---: |
| **Acesso sem instalar app (Web Mobile-First)** | N/A | Não | Não | **Sim** (`/mobile/aluno` e `/mobile/leitor`) |
| **Proteção contra print/clonagem (QR Dinâmico JWT)** | Não | Cartão físico clonável | Parcial (muitas vezes estático) | **Sim** (`qr_token` com expiração de `180s`) |
| **Custo de licença / hardware dedicado** | Baixo | Alto | Médio/Alto | **Zero** (software livre Apache-2.0 em infraestrutura própria) |
| **Importação em lote de planilhas acadêmicas** | Manual | Limitada/Proprietária | Depende de integração | **Sim** (Polars com validação estrita) |
| **Auditoria de entrada/saída em tempo real** | Não | Sim | Parcial | **Sim** (`/admin/movimentacoes` e histórico na portaria) |
| **Suporte multi-vínculo (Aluno, Professor, Servidor, Coordenação)** | Manual | Depende de cadastro | Geralmente só discentes | **Sim** (`TipoVinculo` nativo no modelo) |

---

## 3. Diferenciais Já Consolidados no Projeto

1. **Zero fricção na portaria e para o estudante:** tanto a carteira quanto o leitor funcionam diretamente no navegador (sem exigir publicação ou download em lojas de aplicativos), com leitor QR rodando **WebAssembly local** (`/wasm/zxing_reader.wasm`) para evitar latência ou falhas de CDNs externas.
2. **Segurança e autenticidade por design:** QR Codes dinâmicos assinados com JWT de vida curta impedem reuso de capturas de tela; sessões protegidas por cookies `HttpOnly`, RBAC em camadas, headers OWASP/CSP endurecidos e validação contínua por **Bandit**, **Ruff**, **Trivy**, **OWASP ZAP** e **OWASP pytm**.
3. **Regra de negócio adaptada ao campus:** tratamento específico para estudantes internos (`is_interno`) na alternância automática de `SAIDA`/`ENTRADA` na portaria e suporte completo às modalidades de ensino do IFPE Belo Jardim (Integrado, Subsequente, Superior, Qualificação Profissional, Especialização Técnica e Pós-Graduação).
4. **Independência de fornecedor e operação enxuta:** código aberto (`Apache-2.0`), conteinerizado e implantado em Oracle Cloud Free Tier com observabilidade leve (**Glances**, **Dozzle**, **Dockge**), backup automatizado (`backup_db.py`) e deploy com rollback automático.

---

## 4. Oportunidades de Evolução Pós-Unidade 2

- **Integração direta via API/LDAP com o sistema acadêmico oficial (SUAP/Q-Acadêmico)** para sincronização automática de matrículas sem upload manual de planilhas.
- **Modo offline resiliente (PWA)** para exibição temporária de credencial em áreas do campus sem cobertura de rede.
- **Evolução de concorrência no backend** (`AsyncSession` + rate limiting) conforme diagnóstico documentado em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md).
