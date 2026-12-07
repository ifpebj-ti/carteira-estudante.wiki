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
| **Chave secreta JWT (`SECRET_KEY`)** | Crítica | Forja de sessões administrativas e de QR Codes dinâmicos. |
| **Credenciais e hashes de senha (`senha_hash`)** | Crítica | Acesso não autorizado a contas de titulares, porteiros e administradores. |
| **Dados pessoais dos titulares (CPF, e-mail, matrícula, foto, data de nascimento)** | Alta (LGPD) | Exposição indevida de dados pessoais e acadêmicos. |
| **Histórico de movimentações (`movimentacoes`)** | Média/Alta | Adulteração de registros de entrada/saída ou rastreamento não autorizado. |
| **Disponibilidade da API e do PostgreSQL** | Alta | Indisponibilidade na portaria durante horários de pico de entrada/saída. |

---

## 3. Fronteiras de Confiança (Trust Boundaries)

1. **Internet Pública → Proxy Reverso (HTTPS/SSL):** tráfego dos navegadores mobile/desktop até a VM Oracle Cloud.
2. **Rede Docker Privada:** comunicação interna entre `frontend` (`:3000`), `backend` (`:8000`) e `db` (`:5432`, sem exposição da porta do banco em produção).
3. **Backend → Serviços Externos:** Google OAuth2 (autenticação institucional) e OCI Object Storage S3-compatível (armazenamento de fotos).

---

## 4. Principais Ameaças (STRIDE) e Mitigações Adotadas

| Categoria STRIDE | Ameaça Identificada | Impacto | Mitigações Implementadas no Sistema |
| :--- | :--- | :---: | :--- |
| **Spoofing** | Uso de print/captura de tela de QR Code antigo na portaria | Alto | `qr_token` JWT dinâmico (`HS256`, TTL de `180s`) gerado por `qr_crypto_service.py`, renovado automaticamente em `/mobile/aluno`. Rejeição explícita de tokens de sessão (`account_type`/`role`/`perfil`) no endpoint `/scan`. |
| **Spoofing / XSS** | Roubo de token de sessão via JavaScript (`localStorage`) | Alto | Token armazenado exclusivamente em cookie `HttpOnly` (`access_token`) com `SameSite=Lax` e `Secure=True` em produção; remoção de leituras legadas de `localStorage.getItem("token")`. |
| **Tampering / XSS** | Injeção de scripts maliciosos ou clickjacking no frontend | Alto | `Content-Security-Policy` sem `'unsafe-eval'` em produção e sem CDNs não utilizadas, `object-src 'none'`, `base-uri 'self'`, `form-action 'self'`, `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` e `poweredByHeader: false` (`next.config.js`). |
| **Elevation of Privilege / IDOR** | Titular ou porteiro acessando endpoints ou dados de terceiros | Alto | Controle RBAC no backend (`RoleChecker`, `get_current_user`, `get_current_person`, `verify_person_read_access`, `verify_photo_upload_access`) e isolamento de rotas em `frontend/proxy.ts`. |
| **Tampering / DoS (Uploads)** | Envio de arquivos gigantes, corrompidos, *Zip Bomb* (XLSX) ou *Decompression Bomb* (imagem) | Alto | Leitura em chunks com teto (`read_upload_file_with_limit`: 5 MB fotos / 10 MB planilhas), validação de magic bytes e descompressão segura em `core/upload.py`, validação Pillow (`verify()` + `load()`, máx. `25_000_000` pixels) e teto de `5000` linhas via Polars (`infer_schema=False`). |
| **Information Disclosure** | Vazamento de dados em logs, cache ou headers de resposta | Médio/Alto | Headers `Cache-Control: no-store, no-cache, must-revalidate` nas rotas da API, `X-Powered-By` desativado, bloqueio do `seed_db.py` em produção e remoção de senhas hardcoded (uso de `SEED_DEFAULT_PASSWORD` e `secrets.token_urlsafe` no CI/seed). |
| **Supply Chain / Vulnerabilidades** | Uso de bibliotecas ou imagens Docker com CVEs conhecidas | Alto | Migração de `python-jose` para `PyJWT`, lockfiles (`uv.lock` e `package-lock.json`), **Dependabot** diário, **Bandit** (SAST), **Ruff** (regras `S`), **Trivy** (`CRITICAL,HIGH` bloqueante) e **OWASP ZAP** (DAST autenticado) no CI. |
| **Denial of Service** | Saturação de CPU (`bcrypt`) e pool de conexões no pico | Médio/Alto | Mapeado em [`docs/load-test-report.md`](https://github.com/ifpebj-ti/carteira-estudante/blob/main/docs/load-test-report.md); recomendações priorizadas (pool tuning / `AsyncSession` e rate limiting no login). |

---

## 5. Riscos Residuais e Evoluções Planejadas

- **Rate limiting no login:** ainda não há middleware de limitação de taxa por IP em `/api/v1/auth/login`; mitigação planejada via proxy reverso ou `slowapi` (conforme `docs/load-test-report.md`).
- **Troca ativa e recuperação de senha:** fluxo pendente de implementação completa entre backend e frontend conforme previsto nos controles de segurança da disciplina.
- **LGPD em interfaces administrativas:** recomenda-se avaliar mascaramento parcial de CPF nas listagens administrativas e página dedicada de aviso de privacidade.
