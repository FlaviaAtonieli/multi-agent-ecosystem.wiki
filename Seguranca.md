# Segurança

Resumo dos controles implementados e limitações conhecidas. Documento completo: [SECURITY.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/SECURITY.md).

## Autenticação e sessão

- Senhas com Argon2 (`pwdlib`); sessões opacas (48 bytes aleatórios), só o hash SHA-256 persistido.
- Cookie `HttpOnly` + `SameSite=Lax`, flag `Secure` configurável para HTTPS.
- Revogação de sessão atual ou de todas; limite configurável de sessões ativas.
- Sessão persistida no servidor, não JWT no navegador — facilita revogação e logout global.

## Proteção das requisições

- CSRF double-submit vinculado à sessão. CORS explícito. Lista de hosts confiáveis.
- Rate limit em cadastro/login/renovação/chamadas de modelo, por IP direto (ou `X-Forwarded-For` só quando `TRUSTED_PROXY_IPS` confirma que veio do proxy configurado).
- `/docs`, `/redoc`, `/openapi.json` desligados em `ENVIRONMENT=production`.

## Autorização (RBAC)

| Perfil | Permissões principais |
|---|---|
| `USER` | Solicitações próprias, execução de orquestrações |
| `TECHNICIAN` | Execução + curadoria do catálogo de Agent Skills (criar/importar) |
| `REVIEWER` | Revisão humana (aprovação/rejeição com justificativa) — **não** executa orquestrações nem vê auditoria (separação de funções) |
| `ADMIN` | Administração de usuários/perfis, auditoria completa, isento de cota de tokens |

Promoção de perfil é restrita a `ADMIN`; alterar o papel de alguém revoga as sessões dessa pessoa.

## Segurança da integração com modelos

- Integração desabilitada por padrão; chave só no backend; modelo validado por allowlist.
- Execução liberada a `USER`/`TECHNICIAN`/`ADMIN` (não `REVIEWER`).
- Mascaramento de senha/token/chave/e-mail antes de qualquer chamada externa.
- `Trace ID` + `LLM Call ID` para rastreabilidade; hashes persistidos, conteúdo integral não (por padrão).
- Resposta estruturada validada por Pydantic; aprovação humana obrigatória; nenhuma execução automática de tools.

## Agent Skills

Manifesto obrigatório, domínio/responsabilidade definidos, contratos de entrada/saída validados, executor em allowlist, bloqueio de upload/execução arbitrária de código, atuação read-only na PoC.

## Limitações conhecidas (antes de produção real)

Confirmação de e-mail, recuperação segura de senha, MFA, OAuth 2.0/OIDC corporativo, rate limit distribuído (Redis), gerenciador de segredos, rotação formal de credenciais, retenção de logs, detecção mais ampla de dado sensível, análise de arquivos enviados, proteção contra prompt injection, **monitoramento e alertas** (ver [[Validação e Núcleo Comum|Validacao-e-Nucleo-Comum]]), testes de invasão, revisão de dependências/imagens, resposta a incidentes, revisão jurídica/LGPD.

## Requisitos mínimos de produção

```env
ENVIRONMENT=production
COOKIE_SECURE=true
ALLOW_REGISTRATION=false
AUTO_CREATE_TABLES=false
```

A aplicação **recusa iniciar** com `ENVIRONMENT=production` e `COOKIE_SECURE=false` juntos (`Settings.validate_production_hardening`). Também esperado: HTTPS, domínio real, CORS restrito, credenciais distintas por serviço, segredo fora do Git, backup do Postgres, logs com acesso controlado, pipeline de testes e análise estática (ver [[Validação e Núcleo Comum|Validacao-e-Nucleo-Comum]]).
