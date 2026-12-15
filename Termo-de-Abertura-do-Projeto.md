# **Termo de Abertura do Projeto (TAP)**

> [!NOTE]
> **Registro Histórico (08/08/2026) vs. Escopo Atual da Unidade 2:** este Termo de Abertura documenta o **escopo inicial** definido na abertura do projeto (`08/08/2026`). Ao longo do desenvolvimento até a entrega da **Unidade 2**, o escopo e os fluxos operacionais foram refinados (como a **remoção do módulo/escopo de refeitório** na migração `df757df5473e`, ampliação para servidores/docentes, separação entre QR dinâmico anti-replay e PDF impresso versionado e implantação em VM na Oracle Cloud) — veja o detalhamento na [Seção 6.1](#61-evolução-e-ajustes-de-escopo-até-a-unidade-2) e no [[Documento de Visão|Documento-de-Visao]].

## **1\. Identificação do Projeto**

**Nome do Projeto:** Carteira de Estudante Interno

**Tipo de Projeto:** Desenvolvimento de Sistema Web

**Área:** Gestão e controle de estudantes internos

**Responsável pelo Projeto:** 

**Equipe do Projeto:** Gustavo Beserra, Gustavo Nogueira e Júlio César

**Patrocinador:** CGAE / Instituição de Ensino

**Data de elaboração:** 08 de agosto de 2026

---

## **2\. Justificativa do Projeto**

O controle de entrada e saída dos alunos internos do campus é uma atividade que exige o registro correto dos horários de movimentação dos estudantes. Processos manuais ou pouco integrados podem dificultar a consulta dessas informações, aumentar a possibilidade de erros e tornar o acompanhamento dos alunos mais trabalhoso para a coordenação responsável.

Diante dessa necessidade, o projeto **Carteira de Estudante Interno** propõe o desenvolvimento de uma plataforma web para cadastrar e gerenciar os alunos internos, disponibilizando uma carteira de identificação individual com um **QR Code exclusivo para cada estudante**.

A leitura do QR Code nos momentos de entrada e saída do campus permitirá registrar automaticamente o horário da movimentação, criando um histórico que poderá ser utilizado pela coordenação para acompanhamento e controle dos estudantes.

Além disso, a carteira poderá ser baixada pelo próprio aluno para utilização **offline**, permitindo sua apresentação mesmo quando não houver conexão com a internet. Para estudantes que não possuem celular, será disponibilizada uma alternativa física da carteira por meio do CGAE.

---

## **3\. Objetivo Geral**

Desenvolver uma plataforma web para **identificação e controle da entrada e saída dos alunos internos do campus**, utilizando carteiras estudantis individuais com QR Code para registrar de forma prática, organizada e confiável as movimentações dos estudantes.

---

## **4\. Objetivos Específicos**

* Cadastrar e manter os dados dos alunos internos;  
* Gerar uma carteira de estudante individual para cada aluno;  
* Associar um QR Code único a cada estudante;  
* Permitir que o aluno visualize sua carteira pela plataforma web;  
* Permitir o download da carteira para utilização sem conexão com a internet;  
* Realizar a leitura do QR Code nos momentos de entrada e saída do campus;  
* Registrar automaticamente a data e o horário de cada movimentação;  
* Manter um histórico das entradas e saídas dos alunos;  
* Disponibilizar informações para consulta pela coordenação responsável;  
* Oferecer uma versão física da carteira para alunos que não possuem celular;  
* Reduzir a dependência de registros manuais no controle de movimentação dos estudantes.

---

## **5\. Descrição do Projeto**

O projeto consiste no desenvolvimento de uma **plataforma web de gerenciamento da Carteira de Estudante Interno**.

Cada aluno interno será cadastrado no sistema e receberá uma carteira digital contendo suas informações de identificação e um QR Code exclusivo. A carteira poderá ser acessada pela plataforma e baixada pelo estudante para armazenamento em seu dispositivo, possibilitando sua utilização mesmo em situações sem acesso à internet.

Nos pontos definidos para controle de entrada e saída do campus, o QR Code presente na carteira será lido por um dispositivo autorizado. A partir da leitura, o sistema identifica o estudante e registra a movimentação, incluindo informações como **data, horário e tipo de movimentação (entrada ou saída)**.

A plataforma também deverá disponibilizar recursos administrativos para que a coordenação possa consultar os estudantes cadastrados e seus respectivos registros de movimentação.

Para alunos que não possuem dispositivos móveis, a instituição poderá disponibilizar uma **versão física da carteira**, mantendo o mesmo mecanismo de identificação por QR Code.

---

## **6\. Escopo Inicial**

O projeto contempla:

* Cadastro de alunos internos;  
* Gerenciamento dos dados dos estudantes;  
* Geração de QR Codes individuais;  
* Geração da carteira digital;  
* Visualização da carteira pela plataforma;  
* Download da carteira para uso offline;  
* Leitura dos QR Codes;  
* Registro de entrada e saída;  
* Registro de data e horário das movimentações;  
* Consulta do histórico de movimentações;  
* Área administrativa para gerenciamento dos alunos;  
* Emissão de versão física da carteira;  
* Controle de acesso dos usuários do sistema;  
* Armazenamento dos dados em banco de dados.

### **6.1 Evolução e Ajustes de Escopo até a Unidade 2**

Em contraste com o escopo inicial acima (elaborado em **08/08/2026**), o escopo efetivamente consolidado e entregue na **Unidade 2** apresenta os seguintes ajustes de fluxo e arquitetura:

* **Remoção do escopo de Refeitório:** funcionalidades/perfis ligados a controle de refeitório (`REFEITORIO` e `INSPETOR_REFEITORIO`) foram removidos do modelo e das regras de negócio (migração `df757df5473e`), concentrando a validação física na **Portaria (`PORTARIA`)**.
* **Ampliação dos vínculos atendidos:** além de estudantes internos (`ALUNO`), o sistema passou a contemplar também `PROFESSOR`, `SERVIDOR` e `COORDENACAO` sob os perfis operacionais **Titular**, **Porteiro (`PORTEIRO`)** e **Administrador (`ADMIN`)**.
* **Fluxo de QR Code Dinâmico vs. Impresso (PDF):** o QR exibido na tela do aplicativo tornou-se **dinâmico e de uso único** (`180s`, proteção anti-replay na tabela `used_qr_tokens`), enquanto o download offline em PDF passou a utilizar um QR **`printed` versionado (`card_version`)** com suporte a reemissão administrativa (`reissue-card`).
* **Fluxo de Autenticação, Sessão e Senhas:** adoção de autenticação híbrida (Google SSO institucional + login manual) com cookies `HttpOnly`, revogação server-side no logout (`token_version`) e fluxo completo de alteração de senha autenticada (`Alterar senha`) e recuperação por e-mail (`/esqueci-senha` e `/redefinir-senha` com tokens SHA-256 de uso único).
* **Implantação e Operação:** entrega conteinerizada em VM **Oracle Cloud IaaS** com proxy reverso **OpenResty/Caddy TLS**, importação em lote (`.csv`, `.xlsx`, `.parquet`), fotos em Object Storage **OCI S3**, observabilidade (**Glances**, **Dozzle**, **Dockge**, métricas Prometheus e logs JSON), backups e testes `k6`.

---

## **7\. Principais Entregas**

| Entrega | Descrição |
| :---- | :---- |
| Plataforma Web | Sistema responsável pelo gerenciamento das carteiras e movimentações |
| Cadastro de alunos | Funcionalidade para registrar e administrar os estudantes internos |
| Carteira digital | Documento de identificação individual do aluno |
| QR Code individual | Código único associado a cada estudante |
| Sistema de leitura | Mecanismo responsável por identificar o aluno através do QR Code |
| Registro de movimentações | Armazenamento das entradas e saídas dos estudantes |
| Histórico de movimentações | Consulta dos registros realizados |
| Área administrativa | Interface para gerenciamento e acompanhamento dos alunos |
| Carteira física | Versão impressa da carteira para estudantes sem celular |
| Banco de dados | Estrutura responsável pelo armazenamento das informações |

---

## **8\. Principais Stakeholders**

| Stakeholder | Interesse/Responsabilidade |
| :---- | :---- |
| CGAE | Principal responsável pelo acompanhamento e gerenciamento dos estudantes |
| Alunos internos | Utilizam a carteira para identificação e registro de entrada e saída |
| Instituição de Ensino | Beneficiária do sistema e responsável pela sua adoção |
| Equipe de desenvolvimento | Responsável pela análise, desenvolvimento, testes e manutenção do sistema |
| Responsáveis pela portaria/controle de acesso | Realizam a leitura dos QR Codes nas entradas e saídas |

---

## **9\. Premissas**

Para a execução do projeto, considera-se que:

* A instituição fornecerá os dados necessários para o cadastro dos alunos;  
* Cada estudante terá um identificador único no sistema;  
* Os responsáveis pelo controle de acesso terão acesso aos dispositivos necessários para realizar a leitura dos QR Codes;  
* A infraestrutura necessária para hospedagem do sistema estará disponível;  
* A coordenação será responsável pelo gerenciamento dos alunos e pela emissão das carteiras físicas;  
* Os alunos terão acesso à plataforma para visualizar ou baixar suas carteiras;  
* O QR Code será suficientemente legível tanto na versão digital quanto na versão física;  
* Os usuários responsáveis pelo sistema receberão orientação para sua utilização.

---

## **10\. Restrições**

O projeto apresenta como principais restrições:

* Prazo definido para desenvolvimento e implantação;  
* Recursos financeiros e tecnológicos limitados;  
* Dependência da infraestrutura disponível na instituição;  
* Necessidade de compatibilidade com diferentes dispositivos e navegadores;  
* Necessidade de manter o sistema disponível para realização dos registros;  
* Necessidade de garantir a segurança dos dados dos estudantes;  
* Necessidade de disponibilizar uma alternativa para alunos que não possuem dispositivos móveis.

---

## **11\. Riscos Iniciais**

| Risco | Impacto | Possível Mitigação |
| :---- | :---- | :---- |
| Falha na conexão com a internet durante a leitura | Alto | Avaliar mecanismos de contingência para o registro |
| QR Code ilegível | Médio | Garantir boa qualidade na geração e impressão dos códigos |
| Perda ou alteração indevida de dados | Alto | Implementar autenticação, controle de acesso e backups |
| Uso indevido da carteira por terceiros | Alto | Utilizar identificadores únicos e mecanismos de validação |
| Indisponibilidade do sistema | Alto | Monitoramento e manutenção da infraestrutura |
| Falta de dispositivos para leitura | Médio | Definir previamente os equipamentos necessários |
| Resistência dos usuários à mudança do processo | Médio | Fornecer treinamento e documentação |
| Dados cadastrais incorretos | Médio | Implementar validação e conferência dos dados |

---

## **12\. Requisitos de Alto Nível**

O sistema deverá, inicialmente:

1. Permitir o cadastro e gerenciamento dos alunos internos;  
2. Gerar um QR Code único para cada aluno;  
3. Permitir a geração da carteira digital;  
4. Permitir que o aluno faça o download da carteira;  
5. Permitir a leitura dos QR Codes;  
6. Identificar o estudante a partir do código;  
7. Registrar automaticamente a data e o horário da movimentação;  
8. Diferenciar registros de entrada e saída;  
9. Permitir a consulta do histórico de movimentações;  
10. Possibilitar o gerenciamento dos registros pela coordenação;  
11. Permitir a emissão de carteiras físicas;  
12. Implementar mecanismos de autenticação e autorização;  
13. Proteger os dados armazenados no sistema.

---

## **13\. Cronograma Macro**

| Fase | Principais atividades |
| :---- | :---- |
| 1\. Iniciação | Definição do projeto e levantamento inicial |
| 2\. Levantamento de requisitos | Identificação das necessidades dos usuários |
| 3\. Análise e projeto | Definição da arquitetura, banco de dados e interfaces |
| 4\. Desenvolvimento | Implementação da plataforma e suas funcionalidades |
| 5\. Integração do QR Code | Implementação da geração e leitura dos códigos |
| 6\. Testes | Testes funcionais, segurança e usabilidade |
| 7\. Validação | Avaliação do sistema com os usuários responsáveis |
| 8\. Implantação | Disponibilização do sistema para utilização |
| 9\. Encerramento | Documentação, avaliação e entrega final |

---

## **14\. Recursos Necessários**

### **Recursos humanos**

* Equipe de desenvolvimento;  
* CGAE;  
* Responsáveis pelo controle de entrada e saída;  
* Usuários para validação e testes.

### **Recursos tecnológicos**

* Servidor ou serviço de hospedagem;  
* Banco de dados;  
* Computadores ou dispositivos para administração;  
* Dispositivos para leitura dos QR Codes;  
* Acesso à internet para utilização da plataforma;  
* Impressora para emissão das carteiras físicas.

---

## **15\. Critérios de Sucesso**

O projeto será considerado bem-sucedido quando:

* A plataforma estiver disponível para utilização;  
* Todos os alunos internos puderem ser cadastrados;  
* Cada aluno possuir uma carteira individual com QR Code único;  
* A carteira puder ser acessada e baixada pelos estudantes;  
* O QR Code puder ser lido de forma confiável;  
* As entradas e saídas forem registradas corretamente;  
* A coordenação puder consultar o histórico de movimentações;  
* A versão física da carteira puder ser disponibilizada aos alunos que não possuem celular;  
* Os dados dos estudantes forem armazenados de forma segura;  
* Os usuários responsáveis conseguirem utilizar o sistema sem dificuldades significativas.

---

## **16\. Autoridade do Projeto**

O CGAE será considerada a principal autoridade responsável pela validação das regras de negócio relacionadas ao controle dos estudantes, definição dos responsáveis pela utilização do sistema e aprovação das funcionalidades relacionadas ao processo de entrada e saída.

A equipe de desenvolvimento será responsável pelas decisões técnicas necessárias à implementação do sistema, respeitando os requisitos e restrições definidos pela instituição.

---

## **17\. Aprovação do Projeto**

A aprovação deste Termo de Abertura autoriza formalmente o início do projeto **Carteira de Estudante Interno**, permitindo que a equipe responsável inicie as atividades de levantamento de requisitos, planejamento, desenvolvimento e validação da solução.

**Responsável pela aprovação:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Cargo:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Assinatura:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Data:** **/**/\_\_\_\_\_\_\_\_

---

# **18\. Considerações Finais**

O projeto **Carteira de Estudante Interno** busca modernizar o processo de identificação e controle de movimentação dos alunos internos, substituindo procedimentos manuais ou descentralizados por uma solução digital integrada.

A utilização de QR Codes permitirá agilizar o registro das entradas e saídas, enquanto a carteira digital proporcionará maior praticidade aos estudantes. A disponibilização de uma versão física garante que a solução também seja acessível aos alunos que não possuem dispositivos móveis.

Dessa forma, espera-se que o sistema contribua para um **controle mais organizado, rápido, confiável e acessível dos alunos internos**, fornecendo à coordenação informações que facilitem o acompanhamento da rotina de entrada e saída do campus.
