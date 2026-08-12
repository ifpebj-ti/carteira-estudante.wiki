# 📊 Análise de Concorrência – Carteira do Estudante (Interno e Externo)

## 1. Introdução

Este documento visa analisar sistemas e soluções existentes no mercado para identificação estudantil institucional, controle de acesso e gestão de entrada/saída em instituições de ensino e residências estudantis. A análise compara funcionalidades, usabilidade, segurança e custo, justificando os diferenciais da nossa plataforma: **unificar a identificação digital para todos os estudantes do IFPE (internos e externos)** e integrar um controle operacional ágil de portaria exclusivo para os alunos internos.

## 2. Identificação dos Concorrentes

### 2.1 Nosso Sistema – Carteira do Estudante (IFPE)
- **Descrição**: Plataforma web e mobile de identificação estudantil digital para todos os alunos da instituição (internos e externos), contando com um módulo especializado de controle seguro e automatizado de entrada e saída na portaria para estudantes internos.
- **Website**: Em desenvolvimento
- **Nível de concorrência**: Sistema Avaliado

### 2.2 Módulo Carteira Digital / Controle de Acesso – SUAP (IFs)
- **Descrição**: Módulo integrado ao Sistema Único de Administração Pública (SUAP) que disponibiliza carteira estudantil digital e registro de dados acadêmicos para institutos federais.
- **Website**: [SUAP / IFPE](https://suap.ifpe.edu.br/)
- **Nível de concorrência**: Concorrente Principal

### 2.3 SIGAA Mobile – Módulo Estudante (UFRN / UFPE / Outros)
- **Descrição**: Aplicativo do Sistema Integrado de Gestão de Atividades Acadêmicas que oferece identificação digital do estudante por QR Code e consulta de vínculos.
- **Website**: [SIGAA UFRN](https://sigaa.ufrn.br/)
- **Nível de concorrência**: Concorrente Principal

### 2.4 DNE Digital (Documento Nacional do Estudante – UNE / UBES)
- **Descrição**: Aplicativo oficial em âmbito nacional para emissão de carteira de identificação estudantil digital regulamentada por lei.
- **Website**: [DNE Digital](https://www.documentodoestudante.com.br/)
- **Nível de concorrência**: Concorrente Intermediário

### 2.5 ClipEscola – Módulo Portaria e Saída
- **Descrição**: Plataforma privada de comunicação escolar que possui funcionalidades para controle de entrada/saída, portaria e liberação de alunos por QR Code ou aprovação de responsáveis.
- **Website**: [ClipEscola](https://www.clipescola.com/)
- **Nível de concorrência**: Concorrente Intermediário

### 2.6 SchoolGuard / Controle de Catraca Escolar
- **Descrição**: Sistemas comerciais de controle de acesso físico (catracas e biometria/QR Code) voltados para segurança patrimonial e registro de fluxo em instituições educacionais.
- **Website**: [SchoolGuard / Soluções de Portaria](https://www.schoolguard.com/)
- **Nível de concorrência**: Concorrente Intermediário

### 2.7 StarResident / Gestão de Moradias Universitárias
- **Descrição**: Software especializado na gestão de residências estudantis universitárias (alojamentos), controlando ocupação, permissões de acesso e horários de recolhimento.
- **Website**: [StarResident / Housing Management](https://www.starresident.com/)
- **Nível de concorrência**: Concorrente Menor

### 2.8 carteirinha.com (Soluções Genéricas de Identificação Digital)
- **Descrição**: Plataforma privada SaaS para emissão de carteirinhas digitais institucionais personalizadas para escolas, faculdades e clubes.
- **Website**: [Carteirinha.com](https://www.carteirinha.com/)
- **Nível de concorrência**: Concorrente Menor

---

## 3. Análise Comparativa

### 3.1 Funcionalidades

| Funcionalidade | Nosso Sistema | SUAP | SIGAA Mobile | DNE Digital | ClipEscola | SchoolGuard | StarResident | carteirinha.com |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Carteira digital institucional (Internos e Externos) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ |
| Controle de fluxo na portaria (Entrada/Saída) | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |
| Módulo específico para estudante **Interno/Residente** | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Histórico de saídas e monitoramento de fluxo | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |
| Notificações em tempo real (Portaria/Coordenação) | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ✅ | ❌ |
| Interface moderna e responsiva (Web e Mobile) | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ | ✅ |

### 3.2 Experiência do Usuário

- **Nosso Sistema**: Moderno, intuitivo e centralizado. Atende perfeitamente ao estudante externo como documento digital ágil, enquanto entrega uma interface operacional rápida para a portaria gerenciar os estudantes internos.
- **SUAP**: Funcional e familiar no contexto institucional dos IFs, porém estático e sem recursos operacionais de controle de portaria ou residência.
- **SIGAA Mobile**: Útil para identificação visual básica, mas com navegação burocrática e sem controle de fluxo estudantil.
- **DNE Digital**: Interface moderna focada no estudante, mas restrita apenas à verificação de meia-entrada cultural/evento.
- **ClipEscola**: Excelente experiência mobile, porém com excesso de funcionalidades voltadas para escolas particulares e pais, poluindo o uso acadêmico.
- **SchoolGuard**: Interface voltada estritamente para segurança patrimonial/hardware, com baixa usabilidade para gestão estudantil.
- **StarResident**: Robusto para regras de moradia, mas complexo, engessado e com design visual defasado.
- **carteirinha.com**: Fácil emissão de carteirinhas, porém limita-se ao aspecto estático/visual, sem inteligência de controle de acesso.

### 3.3 Preços

| Concorrente | Preço / Modelo de Custo |
|---|---|
| **Nosso Sistema** | **Gratuito (Institucional / Open-Source)** |
| SUAP | Gratuito (Uso interno dos IFs) |
| SIGAA Mobile | Gratuito para alunos (Licenciamento institucional) |
| DNE Digital | Pago por emissão (Taxa do estudante + frete) |
| ClipEscola | Pago (Mensalidade SaaS por aluno / Escola) |
| SchoolGuard | Pago (Licenciamento de software + Hardware de catraca) |
| StarResident | Pago (Assinatura corporativa em dólar/euro) |
| carteirinha.com | Pago (Plano mensal por volume de carteiras ativas) |

---

## 4. Pontos Fortes e Fracos

### 4.1 Nosso Sistema
- **Pontos Fortes**: Unifica a identificação digital de toda a comunidade discente (estudantes internos e externos) em uma única plataforma gratuita, somando um módulo operacional e automatizado de controle de portaria e recolhimento exclusivo para os alunos internos.
- **Pontos Fracos**: Ainda em fase de desenvolvimento inicial (MVP).

### 4.2 SUAP
- **Pontos Fortes**: Alta confiabilidade, base de alunos já cadastrada na instituição.
- **Pontos Fracos**: Não possui módulo para controle de portaria ou gestão de saídas de residência estudantil.

### 4.3 SIGAA Mobile
- **Pontos Fortes**: Ampla adoção em universidades federais e QR Code nativo.
- **Pontos Fracos**: Sistema pesado, sem rastreabilidade de entrada/saída ou comunicação com a segurança do campus.

### 4.4 DNE Digital
- **Pontos Fortes**: Validade nacional legal e aplicativo fluido.
- **Pontos Fracos**: Custo financeiro para o estudante e total irrelevância para a segurança interna ou rotina do campus.

### 4.5 ClipEscola
- **Pontos Fortes**: Forte sistema de comunicação e notificações push em tempo real.
- **Pontos Fracos**: Alto custo de licenciamento e fluxo pensado para Educação Infantil/Ensino Médio privado (relação escola-pais), não para alunos internos/universitários.

### 4.6 SchoolGuard
- **Pontos Fortes**: Controle físico rigoroso com integração a catracas.
- **Pontos Fracos**: Custo elevado de hardware/instalação e falta de gestão pedagógica/assistência estudantil.

### 4.7 StarResident
- **Pontos Fortes**: Gestão detalhada de alojamentos e regras de moradia estudantil.
- **Pontos Fracos**: Software estrangeiro, caro e com baixa flexibilidade de adaptação para a realidade dos institutos e universidades brasileiras.

### 4.8 carteirinha.com
- **Pontos Fortes**: Praticidade na customização visual e emissão rápida em massa.
- **Pontos Fracos**: Ausência completa de fluxos de entrada, saída, aprovação ou segurança.

---

## 5. Oportunidades de Diferenciação

- **Unificação Inteligente de Perfis**: Uma única carteira digital institucional para estudantes **internos e externos**, evitando a fragmentação de sistemas no campus.
- **Controle de Fluxo Especializado para Internos**: Preencher a lacuna entre o sistema acadêmico padrão (estático) e os sistemas de segurança patrimonial, oferecendo controle de portaria ágil via QR Code sem filas.
- **Rastreabilidade e Segurança Institucional**: Registro de histórico de saídas com notificações automáticas para a coordenação de assistência estudantil.
- **Acessibilidade e Usabilidade Moderna**: Aplicação web/mobile responsiva, intuitiva e totalmente gratuita para a comunidade acadêmica do IFPE.

## 6. Conclusão

A análise evidencia que, embora existam excelentes soluções de identificação digital (como SUAP e DNE) e sistemas avançados de controle de portaria (como ClipEscola), **nenhuma ferramenta atual integra, de forma gratuita e fluida, a carteira digital de toda a comunidade discente ao controle de fluxo específico de estudantes internos/residentes**. 

O nosso sistema se posiciona exatamente nessa oportunidade de mercado: oferecer uma solução leve, segura, de código aberto e sob medida para o IFPE, unificando a identificação de alunos externos e internos enquanto entrega agilidade e controle operacional para a portaria do campus sem custos de licenciamento.