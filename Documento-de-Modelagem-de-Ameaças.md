# Documento de Modelagem de Ameaças

Este documento apresenta a modelagem de ameaças do sistema **Carteira do Estudante Digital (IFPE Campus Belo Jardim)**, alinhada à metodologia **STRIDE**, à automação com **OWASP pytm** no repositório e aos controles implementados na **Unidade 2**.

---

## 1. Ferramenta e Automação no Repositório

A modelagem de dados e fluxos é versionada como código via **OWASP pytm** em [`.github/security/threat_model.py`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/.github/security/threat_model.py) com template em [`.github/security/template.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/.github/security/template.md).

A cada *push* ou *Pull Request* para a branch `main`, o workflow [`.github/workflows/threat-model.yml`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/.github/workflows/threat-model.yml) executa o `pytm` + `Graphviz` e publica como artefato (`owasp-threat-model-report`):
- `threat_report.md` — lista automatizada de ameaças e mitigações.
- `arquitetura_dfd.png` — Diagrama de Fluxo de Dados (DFD) gerado a partir do modelo.

---

## 2. O Que Precisa Ser Protegido (Ativos Críticos)

| Ativo | Sensibilidade | Impacto em caso de comprometimento |
| :--- | :---: | :--- |
| **Chave secreta JWT (`SECRET_KEY`), `token_version` e `card_version`** | Crítica | Forja de sessões administrativas, reutilização de tokens revogados no logout ou uso de vias impressas antigas da carteira. |
| **Credenciais, hashes de senha (`senha_hash`) e tokens de recuperação (`password_reset_tokens`)** | Crítica | Acesso não autorizado ou tomada de conta (`account takeover`) de titulares, porteiros e administradores. |
| **Dados pessoais dos titulares (CPF, e-mail, matrícula, foto, data de nascimento)** | Alta (LGPD) | Exposição indevida de dados pessoais e acadêmicos. |
| **Histórico de movimentações (`movimentacoes`)** | Média/Alta | Adulteração de registros de entrada/saída ou rastreamento não autorizado. |
| **Disponibilidade da API, PostgreSQL e Telemetria (`/metrics`)** | Alta | Indisponibilidade na portaria durante horários de pico ou exposição interna de métricas. |

---

## 3. Fronteiras de Confiança (Trust Boundaries)

1. **Internet Pública → Proxy Reverso (Nginx Proxy Manager / OpenResty e Caddy com SSL/TLS):** tráfego HTTPS externo até a VM Oracle Cloud, com validação de `X-Forwarded-*` restrita a `TRUSTED_PROXY_HOSTS`, bloqueio externo `403` para `/metrics` e **Access Lists** nos painéis auxiliares.
2. **Rede Docker Privada e Loopback (`127.0.0.1`):** comunicação interna entre `frontend` (`:3000`), `backend` (`:8000`) e `db` (`:5432`, sem exposição pública do PostgreSQL), com ferramentas auxiliares (`Dockge`, `Dozzle`) isoladas em loopback (túnel SSH) ou protegidas por Access List no NPM.
3. **Backend → Serviços Externos:** Google OAuth2 (autenticação institucional com domínio validado) e OCI Object Storage S3-compatível (armazenamento privado/controlado de fotos).

---

## 4. Principais Ameaças (STRIDE) e Mitigações Adotadas

| Categoria STRIDE | Ameaça Identificada | Impacto | Mitigações Implementadas no Sistema |
| :--- | :--- | :---: | :--- |
| **Spoofing** | Reutilização de print ou QR Code de outra via na portaria | Alto | QR Code `dynamic` com TTL de `180s` e identificador único (`jti`) **consumido na primeira leitura** (anti-replay); QR `printed` vinculado a `card_version` revogável via `POST /{matricula}/reissue-card`; validação estrita `status == True` e `status_matricula == "Ativo"`; rejeição de tokens de sessão (`account_type`/`role`/`perfil`) no `/scan`. |
| **Spoofing / XSS** | Roubo ou reutilização de token de sessão após logout | Alto | Token gravado exclusivamente em cookie `HttpOnly` (`access_token`) com `SameSite=Lax` e `Secure=True` em produção; remoção de `localStorage`; limpeza simétrica de cookies e **revogação server-side** via incremento de `token_version` em `/api/v1/auth/logout`. |
| **Spoofing / Enumeração** | Força bruta, enumeração de contas no login/recuperação ou proxy spoofing | Alto | **Rate limiting (`slowapi`)** (`5/minute` no login/OAuth/troca de senha, `3/minute` em `forgot-password`/`reset-password`, `30/minute` em `/{matricula}` -> HTTP `429`); **timing equalizer** (`DUMMY_PASSWORD_HASH`) e limite de `72` bytes no `bcrypt`; mensagem neutra anti-enumeração em `/forgot-password`; `ProxyHeadersMiddleware` (camada externa LIFO) aceitando apenas `TRUSTED_PROXY_HOSTS`. |
| **Account Takeover (Reset/Troca de Senha)** | Reutilização, vazamento ou interceptação de link de redefinição de senha | Alto | Tokens de recuperação gerados com `secrets.token_urlsafe(32)`, persistidos apenas como **hash SHA-256** em `password_reset_tokens`, TTL curto (`30` min), **uso único** (`with_for_update()` + `used_at`), envio SMTP em `BackgroundTasks` sem exposição em logs de produção, política forte obrigatória e revogação automática de sessões (`token_version`) após troca/redefinição. |
| **Tampering / XSS** | Injeção de scripts maliciosos ou clickjacking no frontend | Alto | `Content-Security-Policy` sem `'unsafe-eval'` em produção e sem CDNs não utilizadas, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `poweredByHeader: false` (`next.config.js`) e `strict: true` no TypeScript. |
| **Elevation of Privilege / IDOR** | Titular ou porteiro acessando endpoints ou dados de terceiros | Alto | Controle RBAC no backend (`RoleChecker`, `get_current_user`, `get_current_person`, `verify_person_read_access`, `verify_photo_upload_access`), uso exclusivo de rotas `/me` (`/auth/pessoa/me` e `/pessoas/me/printed-qr`) na carteira do titular sem matrícula na URL, e isolamento de rotas em `frontend/proxy.ts`. |
| **Tampering / DoS (Uploads)** | Envio de arquivos gigantes, corrompidos, *Zip Bomb* (XLSX) ou *Decompression Bomb* (imagem) | Alto | Leitura em streaming com teto (`read_upload_file_with_limit`: 5 MB fotos / 10 MB planilhas), validação de magic bytes e descompressão segura em `core/upload.py`, validação Pillow (`verify()` + `load()`, máx. `25_000_000` pixels) e teto de `5000` linhas via Polars (`infer_schema=False`). |
| **Information Disclosure** | Vazamento de dados em logs, `/health`, `/docs`, cache ou `/metrics` | Médio/Alto | Desativação de `/docs`, `/redoc` e `/openapi.json` em produção; `/health` sanitizado (`{"status":"ok"}`/`{"status":"error"}`); `Cache-Control: no-store`; logs JSON usando template de rota e validação de `X-Request-ID` contra *log injection*; bloqueio externo `403` de `/metrics` no Nginx Proxy Manager (OpenResty)/Caddy; `ScanResponse` e `PessoaMovimentacaoResponse` minimizados (LGPD). |
| **Supply Chain / Vulnerabilidades** | Uso de bibliotecas ou imagens Docker com CVEs conhecidas | Alto | Migração de `python-jose` para `PyJWT`, lockfiles (`uv.lock` e `package-lock.json`), **Dependabot**, **Bandit** (SAST), **Ruff** (regras `S`), **Trivy** (`CRITICAL,HIGH` bloqueante) e **OWASP ZAP** (DAST autenticado) no CI. |
| **Denial of Service** | Saturação de CPU (`bcrypt`), paginação ilimitada ou pool de conexões no pico | Médio/Alto | Paginação limitada em `GET /api/v1/pessoas` (`1 <= limit <= 200`); `slowapi` ativo em produção; testes de carga documentados em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md) (com cenários até 1.000 VUs e inclusão do `/movimentacao/scan`). |

---

## 5. Riscos Residuais e Evoluções Planejadas

Na entrega da **Unidade 2**, foram endereçados os riscos críticos previamente mapeados (*rate limiting* via `slowapi`, revogação de sessão via `token_version`, alteração e recuperação segura de senha por token único SHA-256, anti-replay no QR Code dinâmico, endurecimento de `/docs` e `/health` em produção, paginação limitada e publicação do [[Guia de Segurança e Privacidade|Guia-de-Segurança-e-Privacidade]]). Permanecem apenas os seguintes riscos residuais monitorados:

- **Saturação de pool de conexões em carga extrema (>150–169 VUs simultâneas):** conforme diagnosticado em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md), a execução síncrona com 1 worker Uvicorn e `QueuePool` padrão (15 conexões) atinge o limite em picos sintéticos extremos; mitigado em uso normal pelo rate limiting e planejado para evolução futura com `AsyncSession` e múltiplos workers.
- **Dependência de servidor SMTP em produção para recuperação por e-mail:** o envio do link de redefinição exige `SMTP_*` configurado na VM; caso `SMTP_HOST` não esteja ativo, o fluxo não falha nem vaza tokens, permanecendo o **Google SSO institucional** e o suporte administrativo como alternativas de acesso.
- **Mascaramento adicional de CPF em listagens administrativas:** embora as rotas administrativas sejam restritas ao perfil `ADMIN`, pode-se adotar mascaramento parcial progressivo nas tabelas de gestão como defesa em profundidade adicional.
