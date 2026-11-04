# Como Rodar Localmente

## 1. Variáveis de ambiente

Na raiz do projeto:

```powershell
Copy-Item .env.example .env
```

Defina senhas próprias e mantenha a **mesma senha** nas duas variáveis do PostgreSQL:

```env
POSTGRES_PASSWORD=defina-uma-senha-local
DATABASE_URL=postgresql+psycopg://agenthub:defina-uma-senha-local@db:5432/agenthub

BOOTSTRAP_ADMIN_EMAIL=admin@example.com
BOOTSTRAP_ADMIN_PASSWORD=defina-outra-senha-forte
```

## 2. Chave da OpenRouter (opcional, mas necessária pra LLM/RAG)

**Não existe provedor mock** no projeto. Sem chave, a aplicação sobe normalmente com `LLM_ENABLED=false` — só a integração de modelo fica indisponível (orquestrações não executam).

```env
LLM_ENABLED=true
LLM_PROVIDER=openrouter
LLM_MODEL=nvidia/nemotron-3-super-120b-a12b:free
OPENROUTER_API_KEY=defina-sua-chave-da-openrouter
```

O modelo acima é gratuito no catálogo da OpenRouter (50 requisições/dia sem créditos comprados). Crie uma chave em [openrouter.ai/settings/keys](https://openrouter.ai/settings/keys).

> O modelo gratuito tem instabilidade conhecida (erros 503 esporádicos do provedor). Para uso mais estável, qualquer modelo pago da OpenRouter funciona trocando `LLM_MODEL`.

## 3. Login com GitHub (opcional)

Vem desabilitado por padrão (`GITHUB_OAUTH_ENABLED=false`) — login por e-mail/senha funciona sem ele. Passo a passo: [docs/integrations/github-oauth.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/integrations/github-oauth.md).

## 4. Subir os serviços

```powershell
docker compose up --build -d
```

Acessos locais:

| Serviço | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:8000 |
| Swagger | http://localhost:8000/docs |
| Health check | http://localhost:8000/api/v1/health |

Conferir containers e migration aplicada:

```powershell
docker compose ps
docker compose exec backend alembic current
# esperado: 0018_password_reset (head)
```

## 5. Conta inicial

A conta de `BOOTSTRAP_ADMIN_EMAIL` é criada no primeiro start e é dona das Agent Skills oficiais cadastradas pela seed. Desde 14/10/2026 não há papéis de usuário nem página de administração.

## 6. Rodar os testes

**Backend:** os testes marcados com `llm` chamam a OpenRouter de verdade e exigem `OPENROUTER_API_KEY` real. O restante roda sem chave:

```powershell
docker run --rm `
  --mount "type=bind,source=$((Get-Location).Path)\backend,target=/app" `
  -w /app `
  python:3.12-slim `
  sh -c "pip install --no-cache-dir -r requirements-dev.txt && pytest -m 'not llm' --cov=app --cov-report=term"
```

**Frontend:**

```powershell
cd frontend
npm ci
npm test
npm run coverage
```

## CI automático

Todo push e PR roda `ruff`, `mypy` e os testes do backend, além de `tsc`, build e testes do frontend, com as metas de cobertura (75% e 25%), via GitHub Actions (`.github/workflows/ci.yml`) — [status atual](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/actions/workflows/ci.yml).
