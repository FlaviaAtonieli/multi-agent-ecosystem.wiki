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
├── core/               config, segurança, rate limit, métricas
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
       (40 caracteres, 5 palavras com conteúdo e sem repetição: "TESTE TESTE..." fica barrado)
  -> (se QUALIFIED) execução:
       -> seleção de Agent Skills por domínio solicitado
       -> para cada skill: RAG retrieval -> chamada ao Model Gateway -> resposta estruturada
       -> Quality Gate avalia e aprova ou sinaliza revisão humana
       -> resposta final consolidada
  -> durante a execução, a pessoa pode interromper (CANCELLED), completar o contexto e executar de novo
  -> cada etapa vira um evento na timeline (RAG_RETRIEVAL_COMPLETED, AGENT_SKILL_SELECTED, ...)
```

A execução exige um usuário autenticado, `LLM_ENABLED=true` e uma `OPENROUTER_API_KEY` válida. Ela roda em segundo plano, com até 3 skills ao mesmo tempo, e a tela acompanha o andamento pela linha do tempo. **Não existe provedor mock** na aplicação.

## Agent Skills: catálogo, execução, extensibilidade

- Toda Agent Skill nasce `OFFICIAL` (visível e executável por qualquer usuário autenticado) por padrão. `PRIVATE` (só o dono) e `CLAN` (membros de um clã) existem como alternativas.
- Execução acontece via **MCP real** (SDK oficial `mcp`, não um contrato só inspirado no protocolo). O Orquestrador é cliente MCP (`agent_catalog/mcp_client.py`).
- **Dois caminhos de execução:** Skills com dono rodam no servidor **genérico** (`GenericSkillExecutor`), guiado pela persona. As 4 oficiais originais ficam sem dono (`owner_id=None`) e rodam nos servidores MCP próprios de `agent_catalog/mcp_servers/` (`LegacyCodeSkillExecutor` e análogos). A escolha fica em `_module_for_skill`, em `mcp_client.py`.
- Essa generalização é o que torna a extensibilidade plug-and-play barata: uma skill pode declarar qualquer área em texto livre, sem mudança no núcleo do Orquestrador.

## Pipeline RAG

Detalhes em [[Pipeline de IA|Pipeline-de-IA]].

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
