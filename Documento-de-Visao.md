# **1\. Documento de Visão do Projeto**

### **Nome do Projeto**

Carteira Estudantil Web IFPE (ou *IFPE Web ID*)

### **1\. O Problema**

Atualmente, o IFPE carece de um sistema unificado, digital e rastreável para a identificação de seus estudantes e controle de acesso a serviços específicos. A ausência dessa padronização dificulta a diferenciação rápida entre "estudantes gerais" e "estudantes internos", resultando em controles de portaria e refeitório baseados em métodos manuais ou visuais. Isso gera riscos de segurança no campus, lentidão em filas, falta de rastreabilidade do histórico de entradas/saídas.

**2\. Objetivo do Projeto**

Desenvolver um sistema web centralizado de identificação estudantil para **todos** os alunos do IFPE, integrado a um módulo de validação de acesso. O sistema utilizará atributos de categoria ("estudante geral" vs. "aluno interno") para gerenciar permissões. Através da leitura de um QR Code (apresentado na tela do celular pelo navegador ou impresso fisicamente), o sistema web garantirá que o registro de entrada/saída na portaria seja controlado, ágil e restrito aos alunos autorizados.

### **3\. Público-Alvo (Stakeholders)**

* **Estudantes (Geral):** Necessitam de identificação institucional acessível via navegador.  
* **Estudantes Internos:** Necessitam de identificação e liberação de acessos específicos (portaria).  
* **CGAE (Cliente/Gestão):** Precisa de um painel web para gerenciar os alunos, definir categorias e extrair relatórios de acesso e consumo.  
* **Operadores (Portaria e Refeitório):** Precisam de uma interface web ágil (operada via computador ou tablet) para validar o acesso no dia a dia.

### **4\. Escopo do Produto (MVP \- Marco 1 e Desenvolvimento Inicial)**

**O que ESTÁ NO ESCOPO (Fase 1):**

* Modelagem e banco de dados centralizado de Alunos com suporte a Categorias (Interno/Geral).  
* **Aplicação 100% Web Responsiva** dividida nos seguintes módulos:  
  * **Portal do Aluno:** Interface web responsiva para o estudante visualizar sua carteira digital, exibir o QR Code e gerar uma versão em PDF para impressão (carteira física).  
  * **Módulo de Operação (Portaria):** Interface web para leitura e validação do QR Code. A leitura poderá ser feita por um leitor de código de barras USB conectado ao computador ou pela webcam/câmera do dispositivo rodando o navegador.  
  * **Painel Administrativo:** Interface web restrita para o CGAE cadastrar alunos, alterar categorias e visualizar relatórios básicos.  
* Regras de negócio no refeitório limitadas por turno/horário e bloqueio por categoria.

