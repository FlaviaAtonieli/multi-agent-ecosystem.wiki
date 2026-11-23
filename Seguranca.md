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

## Autorização

Desde 14/10/2026 não há papéis de usuário: todo usuário autenticado tem as mesmas permissões, e o acesso é controlado por:

| Recurso | Quem pode |
|---|---|
| Solicitações, orquestrações e revisão humana | Só quem abriu a solicitação |
| Trilha de auditoria | Cada usuário vê os eventos das próprias solicitações |
| Agent Skills | Qualquer usuário cria ou importa. Editar, desativar e reativar fica com quem criou (numa skill de comitê, também com o dono do comitê) |
| Comitês | Regras por comitê; o dono altera as configurações |
| Repositórios do comitê | Mesma regra de quem registra skills no comitê |

Regra completa em [SECURITY.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/SECURITY.md#autorização).

## Segurança da integração com modelos

- Integração desabilitada por padrão; chave só no backend; modelo validado por allowlist.
- Execução liberada a qualquer usuário autenticado, com cota diária de tokens opcional.
- Mascaramento de senha/token/chave/e-mail antes de qualquer chamada externa.
- `Trace ID` + `LLM Call ID` para rastreabilidade; hashes persistidos, conteúdo integral não (por padrão).
- Resposta estruturada validada por Pydantic; revisão humana quando o Quality Gate não aprova; nenhuma execução automática de tools.

## Repositórios do comitê

Só `https://github.com/dono/repositorio`, com download sempre pelo endereço da API do GitHub configurado (sem SSRF). O pacote é lido em memória, nada é gravado em disco nem executado, caminhos `../`, links simbólicos e binários são ignorados, e há limites de download, arquivos, tamanho por arquivo, caracteres e tamanho descompactado.

## Login com GitHub e Google

Com o PR #122, se o login social estiver ligado sem ID ou sem secret, o backend sobe normalmente, desliga só aquele login e registra o motivo no log. Antes, essa configuração incompleta impedia o backend de subir e derrubava o site (aconteceu em 13/11/2026).

## Agent Skills

Manifesto obrigatório, domínio/responsabilidade definidos, contratos de entrada/saída validados, executor em allowlist, bloqueio de upload/execução arbitrária de código, atuação read-only na PoC.

## Limitações conhecidas (antes de produção real)

Confirmação de e-mail, MFA, OAuth 2.0/OIDC corporativo, rate limit distribuído (Redis), gerenciador de segredos, rotação formal de credenciais, retenção de logs, detecção mais ampla de dado sensível, análise de arquivos enviados, proteção contra prompt injection, testes de invasão, revisão de dependências/imagens, resposta a incidentes, revisão jurídica/LGPD.

## Requisitos mínimos de produção

```env
ENVIRONMENT=production
COOKIE_SECURE=true
ALLOW_REGISTRATION=false
AUTO_CREATE_TABLES=false
```

A aplicação **recusa iniciar** com `ENVIRONMENT=production` e `COOKIE_SECURE=false` juntos (`Settings.validate_production_hardening`). Também esperado: HTTPS, domínio real, CORS restrito, credenciais distintas por serviço, segredo fora do Git, backup do Postgres, logs com acesso controlado, pipeline de testes e análise estática (ver [[Validação e Núcleo Comum|Validacao-e-Nucleo-Comum]]).
