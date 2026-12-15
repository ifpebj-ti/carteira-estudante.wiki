# Manual de Uso – Carteira de Estudante Digital (IFPE Campus Belo Jardim)

Este manual descreve os perfis de acesso, os fluxos principais, as instruções passo a passo de utilização e as limitações conhecidas do sistema **Carteira de Estudante Digital** do IFPE Campus Belo Jardim.

---

## 1. Perfis de Usuário e Controle de Acesso (RBAC)

O sistema utiliza autenticação baseada em cookie `HttpOnly` (`access_token`) e restringe automaticamente as rotas conforme o tipo de conta e papel do usuário:

| Perfil | Tipo de Conta | Rota Inicial | O que pode fazer |
| :--- | :--- | :--- | :--- |
| **Titular** *(Estudante, Professor, Servidor, Coordenação)* | `pessoa` | `/mobile/aluno` | Visualizar carteira digital, ampliar QR Code dinâmico, enviar/alterar foto de identificação e consultar seus últimos acessos. |
| **Porteiro** *(Portaria)* | `operador` (`PORTEIRO`) | `/mobile/leitor` | Escanear QR Codes via câmera para registrar entrada/saída na portaria e visualizar o histórico recente de passagens. |
| **Administrador** *(TI / Coordenação)* | `operador` (`ADMIN`) | `/admin` | Visualizar métricas e últimas movimentações, listar/buscar/editar alunos, importar alunos em lote via CSV, auditar movimentações e também acessar `/mobile/leitor`. |

> **Observação de sessão:** A sessão é compartilhada pelo navegador via cookie `HttpOnly`. Para testar simultaneamente perfis distintos (ex.: Administrador e Titular) no mesmo computador, utilize uma **Janela Privativa** ou perfis de navegador diferentes.

---

## 2. Acesso ao Sistema (Login e Logout)

### 2.1. Login Manual (Todos os perfis)
1. Acesse a página inicial (`/`).
2. No campo **Matrícula, E-mail ou Login**, informe:
   - **Titular:** número de matrícula (ex.: `20241EWBJ0999`) ou e-mail institucional.
   - **Operador (`ADMIN` / `PORTEIRO`):** login de operador (ex.: `admin_teste`, `porteiro_teste` ou e-mail cadastrado).
3. Digite sua **Senha** (é possível alternar a visibilidade pelo ícone de olho).
4. Clique em **Entrar no Sistema**. O redirecionamento ocorre automaticamente para a interface do seu perfil (`/mobile/aluno`, `/mobile/leitor` ou `/admin`).

### 2.2. Login com Google (SSO Institucional para Operadores)
1. Na página inicial (`/`), clique em **Entrar com Google**.
2. Selecione sua conta Google institucional autorizada.
3. Caso o e-mail não esteja cadastrado como operador, pertença a domínio não autorizado, não esteja verificado ou a conta esteja inativa, a tela de login exibirá uma mensagem explicativa de erro.

### 2.3. Recuperar Senha Esquecida (`/esqueci-senha` e `/redefinir-senha`)
1. Na página inicial (`/`), clique em **Esqueceu a senha?** acima do campo **Senha**.
2. Em `/esqueci-senha`, informe sua **Matrícula, E-mail ou Login** e clique em **Enviar link de recuperação**.
3. Por proteção anti-enumeração, o sistema exibe uma mensagem neutra informando que enviará instruções caso a conta exista e esteja ativa (`RATE_LIMIT_PASSWORD_RECOVERY`: até 3 solicitações por minuto).
4. Caso a conta possua e-mail cadastrado e o serviço SMTP esteja configurado, abra o link recebido por e-mail (`/redefinir-senha?token=...`, válido por **30 minutos** e de **uso único**).
5. Digite e confirme a **Nova senha** respeitando os 5 requisitos exibidos na tela (mínimo de 8 caracteres, 1 letra maiúscula, 1 minúscula, 1 número e 1 caractere especial) e clique em **Redefinir senha**.
6. Ao concluir, sessões anteriores são revogadas e você retorna à tela inicial (`/?notice=password-reset`). Caso o link esteja ausente, expirado ou já utilizado (`400`), utilize o botão exibido na tela para solicitar um novo link em `/esqueci-senha`.

### 2.4. Alterar Senha na Área Logada
1. Em qualquer interface autenticada (`/mobile/aluno`, `/mobile/leitor` ou `/admin/*`), clique em **Alterar senha** no cabeçalho superior.
2. No modal exibido, informe a **Senha atual**, a **Nova senha** (diferente da atual e dentro da política de segurança) e repita em **Confirmar nova senha**.
3. Clique em **Salvar nova senha**. Por segurança, a sessão atual é encerrada (`token_version` incrementado e cookie `HttpOnly` limpo) e o sistema redireciona para `/?notice=password-changed` para novo login com a senha atualizada.

### 2.5. Encerrar Sessão (Logout)
- No **Painel Administrativo (`/admin`)**, clique em **Sair da conta** no canto superior direito.
- Nas interfaces **Mobile (`/mobile/aluno` e `/mobile/leitor`)**, clique em **Sair da conta** no cabeçalho superior direito.

---

## 3. Fluxos por Perfil

### 3.1. Titular — Minha Carteira Digital (`/mobile/aluno`)

1. **Visualização da Credencial:**
   - Exibe status da carteira (**Ativa** ou **Inativa**), nome completo, vínculo institucional (*Estudante*, *Professor(a)*, *Servidor(a)* ou *Coordenação*), curso/vínculo, matrícula/identificação e foto.
2. **QR Code Dinâmico:**
   - O QR Code exibido é assinado via JWT com validade temporária (padrão: `180` segundos) e renovado automaticamente antes do vencimento e ao retornar o foco à aba.
   - Clique diretamente sobre o QR Code ou no botão **Ampliar QR** para abrir o visor em tela modal de alto contraste na hora de apresentar na portaria. Pressione `Esc`, clique fora ou no botão **X** para fechar.
3. **Envio ou Alteração da Foto de Identificação:**
   - Toque no ícone de câmera sobre a foto da carteira ou no botão **Enviar Foto / Alterar Foto** no card **Meus Dados**.
   - Selecione uma imagem nos formatos **JPG, JPEG, PNG ou WEBP** com tamanho máximo de **5 MB** (recomenda-se foto 3x4 recente, nítida, sem óculos escuros ou boné).
   - Confira a prévia no modal e clique em **Confirmar e Enviar**. O processamento ocorre em segundo plano e a carteira é atualizada automaticamente.
4. **Meus Dados e Acessos Recentes:**
   - Consulte CPF, modalidade/categoria e e-mail institucional.
   - No card **Acessos Recentes**, veja até os 5 últimos registros (Entrada/Saída, local e data/hora) e clique em **Atualizar** para recarregar os registros.

---

### 3.2. Porteiro — Leitor de Portaria (`/mobile/leitor`)

1. **Conceder Permissão da Câmera:**
   - Ao abrir `/mobile/leitor`, permita o acesso à câmera quando solicitado pelo navegador.
   - Quando o vídeo iniciar, o indicador superior mudará de **INICIANDO** para **AO VIVO**.
   - Caso haja mais de uma câmera conectada, selecione o dispositivo desejado no seletor **Selecionar câmera** abaixo do visor.
2. **Validar Entrada ou Saída:**
   - Aponte o QR Code apresentado pelo titular para o enquadramento do visor.
   - O leitor aplica intervalo de *debounce* (3 segundos) para evitar leituras duplicadas e exibe o resultado sobre o visor:
     - **Acesso Permitido! (verde):** exibe foto (quando cadastrada), nome, vínculo e sentido registrado (**Entrada** ou **Saída**). O sistema alterna automaticamente Entrada/Saída com base no histórico do dia (e para estudantes internos sem registro no dia, a primeira leitura inicia como Saída).
     - **Acesso Negado (vermelho):** exibido quando a carteira está inativa/bloqueada, quando o QR Code está expirado ou quando o token é inválido.
3. **Histórico da Portaria:**
   - Toque na aba **Histórico** na barra inferior para visualizar os últimos 30 registros validados na portaria, com botão **Atualizar**.
4. **Tratamento de Sessão Substituída:**
   - Se outra conta sem perfil de operador for autenticada no mesmo navegador, um aviso **Sessão de portaria inativa** será exibido com o botão **Entrar como Porteiro**.

---

### 3.3. Administrador — Painel Administrativo (`/admin`)

O menu lateral permite navegar entre **Dashboard**, **Alunos** e **Movimentações** (no celular/tablet, use o botão de menu no canto superior esquerdo).

1. **Dashboard (`/admin`):**
   - Apresenta os cartões de métricas (**Total de Alunos**, **Movimentações Hoje**, **Entradas**, **Saídas**) e a tabela **Movimentações Recentes** com os 5 últimos registros e atalho **Ver Tudo**.
2. **Gestão de Alunos (`/admin/alunos`):**
   - Exibe os totais de alunos, matrículas ativas e evadidos/trancados.
   - Use a barra **Pesquisar por nome ou matrícula...** para filtrar em tempo real e os botões **Anterior / Próximo** para navegar nas páginas (10 itens por página).
   - **Importar CSV:** clique em **Importar CSV**, selecione um arquivo `.csv` não vazio contendo as colunas obrigatórias `matricula`, `nome`, `cpf` e `tipo_vinculo` (até 10 MB e 5.000 linhas). O processamento é enfileirado em segundo plano e uma notificação confirma o recebimento.
   - Clique no **nome do aluno** para abrir os detalhes ou no ícone de **lápis** para editar.
3. **Detalhes do Aluno (`/admin/aluno/[id]`):**
   - Exibe status cadastral, dados pessoais, histórico de movimentações do titular, contadores de acessos e pré-visualização visual da carteira digital.
4. **Edição de Cadastro (`/admin/editar/[id]`):**
   - Permite atualizar **Nome Completo**, **E-mail**, **Curso** e **CPF** (a matrícula permanece bloqueada como identificador). Clique em **Salvar Alterações** para persistir e retornar automaticamente à listagem.
5. **Auditoria de Movimentações (`/admin/movimentacoes`):**
   - Exibe contadores do dia (**Movimentos Hoje**, **Entradas Hoje**, **Saídas Hoje**).
   - Filtre registros por **Nome do Titular**, **Matrícula / ID** e **Tipo de Movimento** (*Todos*, *Entrada*, *Saída*) com paginação de 10 itens por página.

---

## 4. Responsividade e Acessibilidade

- **Layouts adaptáveis:**
  - A tela de login (`/`), as telas mobile (`/mobile/aluno` e `/mobile/leitor`) e o painel administrativo (`/admin/*`) adaptam grades, espaçamentos e colunas de tabelas para **smartphones**, **tablets** e **desktops** (com menu lateral retrátil no mobile e colunas secundárias ocultas progressivamente em telas estreitas para evitar quebra visual).
- **Acessibilidade:**
  - Formulários com rótulos associados (`label` / `htmlFor`), mensagens de erro com `role="alert"`, modais com `role="dialog"` / `aria-modal="true"` e fechamento via tecla `Esc`, e controles de ícones (menu, busca, edição, alternância de senha e logout) identificados com `aria-label`.

---

## 5. Limitações Conhecidas

- **Câmera em contexto seguro:** navegadores bloqueiam a câmera de `/mobile/leitor` fora de `HTTPS` ou `http://localhost:3000`. Em produção ou rede local via IP, acesse sempre via `HTTPS`.
- **QR Code dinâmico e modo offline:** o QR Code da carteira (`/mobile/aluno`) expira em `180` segundos e requer conectividade para renovação; o botão **Salvar Offline** ainda não realiza download/cache offline da credencial.
- **Gestão cadastral por vínculo e edição avançada:** a listagem de `/admin/alunos` exibe atualmente apenas registros com `tipo_vinculo = ALUNO` (demais vínculos — `PROFESSOR`, `SERVIDOR` e `COORDENACAO` — autenticam normalmente em `/mobile/aluno`). A tela `/admin/editar/[id]` edita `nome`, `email`, `curso` e `cpf` (alteração de `status`, `tipo_vinculo`, `modalidade` e `is_interno` ainda não está exposta na UI).
- **Importação em lote na UI:** embora o backend suporte `.csv`, `.xlsx` e `.parquet`, o seletor da tela `/admin/alunos` aceita atualmente apenas `.csv`.
- **Ações administrativas em evolução:** os botões **Exportar Relatório** (`/admin/movimentacoes`), **Imprimir Carteira**, **Baixar Carteira**, **Ver Logs de Segurança**, **Ver Completo** e o indicador **Média Permanência** (`/admin/aluno/[id]`), bem como o link **Esqueceu a senha?** (`/`) e a rota **/admin/relatorios** do menu lateral ainda não possuem fluxos completos implementados.
- **Consultas de movimentações no painel admin:** o Dashboard e a tela de Auditoria carregam os detalhes a partir dos registros retornados por `GET /api/v1/pessoas` (limite padrão de 100 registros na API).
