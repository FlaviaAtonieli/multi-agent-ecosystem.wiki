# Arquitetura

## Objetivo

Validar uma arquitetura de integração de agentes especialistas em ambientes corporativos. O foco não é um agente universal, mas coordenar capacidades com responsabilidades, contratos e limites definidos — uma solicitação técnica é qualificada, associada a um `Trace ID`, encaminhada às Agent Skills adequadas, validada pelo Quality Gate e reconstruível depois pelos registros de auditoria.

## Decisão estrutural: monólito modular

Primeira versão com dois projetos:

- **`frontend`** (React + Vite + TypeScript): interface, navegação, estado de apresentação. Nunca decide autorização — todas as verificações de acesso ficam no backend.
- **`backend`** (FastAPI + SQLAlchemy): autenticação, autorização, regras, persistência, integração com modelos e auditoria.

PostgreSQL guarda usuários, sessões, solicitações, execuções e invocações. Docker Compose organiza o ambiente local.

## Componentes do backend

```text
app/
├── agent_catalog/     catálogo de Agent Skills + cliente/servidores MCP
├── agent_manifest/    parsing e validação do manifesto modelo.md
├── api/                rotas REST por versão (v1)
├── core/               config, segurança, rate limit, papéis (RBAC)
├── db/                 seeds (conhecimento RAG, Agent Skills oficiais)
├── llm/                prompts e abstração de provedor de modelo
├── models/             tabelas SQLAlchemy
├── quality_gate/       regras explicáveis de aprovação/sinalização
├── rag/                ingestão, embeddings, retrieval
├── schemas/             contratos Pydantic de entrada/saída da API
└── services/            orquestração, autenticação, LLM, etc.
```

## Fluxo de uma orquestração

```text
Usuário autenticado
  -> cria uma solicitação técnica
  -> Trace ID gerado
  -> contexto avaliado -> AWAITING_CONTEXT ou QUALIFIED
  -> (se QUALIFIED) execução:
       -> seleção de Agent Skills por domínio solicitado
       -> para cada skill: RAG retrieval -> chamada ao Model Gateway -> resposta estruturada
       -> Quality Gate avalia e aprova ou sinaliza revisão humana
       -> resposta final consolidada
  -> cada etapa vira um evento na timeline (RAG_RETRIEVAL_COMPLETED, AGENT_SKILL_SELECTED, ...)
```

A execução exige um usuário autenticado com qualquer papel exceto `REVIEWER` (separação de funções: quem revisa não é quem produz), `LLM_ENABLED=true` e uma `OPENROUTER_API_KEY` válida real — **não existe provedor mock** em lugar nenhum do projeto.

## Agent Skills: catálogo, execução, extensibilidade

- Toda Agent Skill nasce `OFFICIAL` (visível/executável por qualquer usuário autenticado) por padrão. `PRIVATE` (só o dono + ADMIN) e `CLAN` (membros de um clã) existem como alternativas.
- Execução acontece via **MCP real** (SDK oficial `mcp`, não um contrato só inspirado no protocolo). O Orquestrador é cliente MCP (`agent_catalog/mcp_client.py`).
- **Achado de arquitetura** (documentado durante a adição do 5º domínio): existem servidores MCP dedicados por domínio em `agent_catalog/mcp_servers/` (`LegacyCodeSkillExecutor` e análogos), mas eles só são selecionados para uma skill com `owner_id=None` — caminho que nenhum endpoint da API cria. Na prática, **toda** Agent Skill (as 10 oficiais incluídas) roda pelo servidor **genérico** (`GenericSkillExecutor`), orientado pelo campo `persona_instructions` do manifesto de cada skill.
- Essa generalização é o que torna a extensibilidade plug-and-play barata: os domínios adicionados depois dos 3 originais (Segurança da Informação, e os 6 da leva mais recente) não exigiram nenhuma mudança no núcleo do Orquestrador — só um `Literal` novo, um corpus RAG e um manifesto. Ver [[Domínios de Agent Skills|Dominios-de-Agent-Skills]].

## Pipeline RAG

- Ingestão de artefatos em `knowledge_chunks`, recuperação por similaridade de cosseno antes de cada chamada de modelo.
- **Sem `pgvector`/índice ANN** — retrieval roda em memória, adequado ao volume da PoC; limite conhecido, não permanente.
- **Sem isolamento por domínio**: todos os `knowledge_chunks` de todas as skills competem no mesmo ranking (o domínio só entra como viés de texto na query, não como filtro). Qualidade medida (Precision@k/Recall@k/MRR) nos 4 domínios originais — ver [[Validação e Núcleo Comum|Validacao-e-Nucleo-Comum]].

## Limites arquiteturais (decisões deliberadas)

- Frontend nunca recebe chave de provedor de modelo.
- Token bruto de sessão só existe no cookie do navegador; banco guarda hash.
- Uma chamada de modelo não habilita executor nem altera permissões.
- A PoC atua em modo consultivo e read-only — nenhuma execução automática de tools ou publicação.
- A decisão final permanece sob responsabilidade humana (aprovação/rejeição com justificativa).

## Evolução prevista (módulos do RFC ainda sem extração própria)

`interaction_advisor/`, `orchestration/` e `traceability/` não têm módulo dedicado ainda — as responsabilidades já existem, hoje concentradas em `orchestration_service.py`/`OrchestrationEvent`. Extrair módulos próprios é reorganização, não capacidade nova.
