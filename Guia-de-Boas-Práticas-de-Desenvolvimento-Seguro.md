# 🛡️ Guia de Boas Práticas de Desenvolvimento Seguro – Carteira Estudantil Web

## Visão Geral
Este guia estabelece diretrizes de segurança para o desenvolvimento do sistema **Carteira Estudantil Web IFPE**, visando proteger dados pessoais e acadêmicos, garantir a integridade dos registros de acesso (catracas/portaria) e assegurar o uso responsável da plataforma por estudantes e administração. As práticas aqui descritas seguem os princípios da OWASP e estão alinhadas com os requisitos não funcionais e arquiteturais definidos no projeto.

## 1. Autenticação e Autorização

### 1.1 Boas Práticas
* Utilizar autenticação baseada em JWT (JSON Web Tokens) via protocolo OAuth2.
* Armazenar senhas com hash seguro e salt (ex: Bcrypt ou Argon2 via biblioteca `passlib`).
* Implementar controle de acesso rigoroso baseado em papéis (RBAC):
  * Aluno (Acesso restrito à própria carteira);
  * Portaria/Catraca (Acesso de leitura para validação via QR Code/NFC);
  * Administrador / CGAE (Gestão de usuários e relatórios).
* Expirar tokens inativos após tempo pré-definido (ex: Access Token = 30 minutos, Refresh Token = 7 dias).
* Proteger rotas administrativas e de registro de movimentação utilizando injeção de dependência para verificar a validade do token e as permissões.

### 1.2 O que evitar
* Senhas armazenadas em texto plano ou com algoritmos obsoletos (MD5, SHA1).
* Sessões infinitas sem expiração de token.
* Falta de verificação de permissões nas rotas do backend (confiar apenas no bloqueio de telas do frontend).

## 2. Upload Seguro de Arquivos

### 2.1 Boas Práticas
* Aceitar estritamente formatos de imagem seguros (ex: `.jpeg`, `.png`) para a foto da carteira.
* Verificar o tipo MIME real do arquivo no backend, ignorando a extensão informada no nome do arquivo.
* Limitar rigorosamente o tamanho dos uploads (ex: máx. 2MB ou 5MB).
* Armazenar os arquivos com nomes aleatórios (ex: UUIDs), sem expor caminhos originais ou nomes descritivos.

### 2.2 O que evitar
* Permitir extensões múltiplas ou perigosas (`.php`, `.exe`, `.sh`).
* Salvar os arquivos dentro do diretório público de execução da API.

## 3. Validação e Sanitização dos Dados

### 3.1 Boas Práticas
* Validar todos os dados recebidos utilizando Schemas do Pydantic (validação de tipos, tamanhos e formatos no FastAPI).
* Sanitizar campos de entrada de texto para prevenir ataques de XSS e Injeção SQL.
* Delegar a construção das consultas SQL estritamente ao SQLAlchemy (ORM) para garantir a parametrização automática.

### 3.2 O que evitar
* Confiança cega nos dados enviados pelo frontend.
* Construção de queries SQL com concatenação direta de strings (`f-strings` ou `.format()`).

## 4. Criptografia e Proteção de Dados

### 4.1 Boas Práticas
* Aplicar hashing unidirecional (Bcrypt) em senhas e PINs.
* Utilizar HTTPS (SSL/TLS) obrigatório em todas as comunicações em ambiente de produção (via proxy reverso/Nginx).
* Garantir que a URL do QR Code da carteirinha contenha assinaturas digitais ou tokens de uso único para evitar falsificações ou prints de tela.

## 5. Logs e Auditoria

### 5.1 Boas Práticas
* Registrar ações críticas: logins, falhas repetidas de autenticação, geração de nova carteira e registros de *MovimentacaoPortaria*.
* Armazenar logs garantindo que **nenhum dado sensível** (senhas, tokens JWT completos, dados bancários) seja escrito no console ou no arquivo.
* Incluir data (timestamp UTC), ID do usuário e IP nas entradas de log.

## 6. Segurança e Frontend

### 6.1 Boas Práticas
* Utilizar CSP (Content Security Policy) no Next.js para prevenir XSS.
* Armazenar o JWT de forma segura (preferencialmente em `HttpOnly Cookies` em produção).
* Implementar feedback genérico em falhas de login (ex: "Credenciais inválidas" em vez de "Usuário não existe").

## 7. Proteções contra Ataques Comuns

### 7.1 Boas práticas específicas para a stack

| Tecnologia/Ferramenta | Boas Práticas de Segurança |
|---|---|
| **FastAPI (Python)** | - Validação estrita de I/O com Pydantic<br>- Injeção de dependência (`Depends`) para verificação de tokens OAuth2 em rotas restritas |
| **SQLAlchemy (ORM)** | - Uso exclusivo da sintaxe da ORM para consultas parametrizadas<br>- Prevenção nativa contra SQL Injection |
| **PostgreSQL** | - Isolamento em contêiner Docker fechado sem expor portas externamente<br>- Uso de senhas fortes via `.env` |
| **Next.js** | - Configuração de headers seguros (Helmet, CSP)<br>- Sanitização rigorosa ao renderizar HTML dinâmico |
| **Dependabot (GitHub)** | - Monitoramento contínuo para garantir zero vulnerabilidades críticas nos pacotes |
| **Bandit / Flake8** | - Integrar análise SAST no CI/CD<br>- Detectar credenciais hardcoded e falhas no Python |

## 8. Testes de Segurança

### 8.1 Boas Práticas
* Automatizar testes na esteira de CI via GitHub Actions.
* Realizar testes manuais de:
  * Permissões quebradas (ex: alunos acessando admin).
  * Submissão de dados inválidos (garantindo erro 422 Unprocessable Entity).
  * Upload de arquivos maliciosos.
* Adotar ferramentas de análise estática e auditoria periódica.

## 9. Manutenção e Atualizações

### 9.1 Boas Práticas
* Manter a vigilância sobre a aba "Security" do GitHub e resolver alertas do Dependabot.
* Realizar revisões de código (code review) focadas também em segurança antes de aprovar PRs.
* Assegurar que variáveis de ambiente `.env` nunca sejam enviadas para o repositório.

## 10. Cultura de Segurança na Equipe
* Incentivar todos os membros da equipe a pensar em segurança desde o início.
* Discutir ameaças e soluções em reuniões de sprint.
* Garantir a rastreabilidade: toda Task fechada deve ter um PR correspondente revisado.

## 11. Conclusão
Este guia serve como base para garantir que o desenvolvimento do sistema Carteira Estudantil Web seja seguro, confiável e mantenha a integridade dos dados dos usuários. A aplicação dessas práticas protegerá a privacidade dos estudantes, evitará falhas críticas e garantirá a conformidade com as exigências acadêmicas.