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
└── services/            orquestração (núcleo, execução em segundo plano e perguntas),
                         repositórios do comitê, avaliação humana, autenticação, LLM
```

## Fluxo de uma orquestração

```text
Usuário autenticado
  -> cria uma solicitação técnica
  -> Trace ID gerado
  -> contexto avaliado -> AWAITING_CONTEXT ou QUALIFIED
       (40 caracteres, 5 palavras com conteúdo e sem repetição: "TESTE TESTE..." fica barrado)
  -> (se QUALIFIED) execução:
       -> Agent Skills ativas do comitê escolhido (a pessoa pode escolher quais)
       -> quem escreve código roda depois dos outros e recebe os requisitos deles
       -> para cada skill: busca na base global e nos repositórios do comitê -> chamada ao Model Gateway -> resposta estruturada
       -> Quality Gate avalia e aprova ou sinaliza revisão humana
       -> resposta final consolidada: resumo, material desenvolvido (arquivos e ZIP) e a resposta de cada agente
       -> cada resposta de agente pode ser avaliada como útil ou não útil, com motivo
  -> durante a execução, a pessoa pode interromper (CANCELLED), completar o contexto e executar de novo
  -> cada etapa vira um evento na timeline (RAG_RETRIEVAL_COMPLETED, AGENT_SKILL_SELECTED, ...)
```

A execução exige um usuário autenticado, `LLM_ENABLED=true` e uma `OPENROUTER_API_KEY` válida. Ela roda em segundo plano, com até 3 skills ao mesmo tempo, e a tela acompanha o andamento pela linha do tempo. **Não existe provedor mock** na aplicação.

## Agent Skills: catálogo, execução, extensibilidade

- Toda Agent Skill nasce `OFFICIAL` (visível e executável por qualquer usuário autenticado) por padrão. `PRIVATE` (só o dono) e `CLAN` (membros de um comitê) existem como alternativas.
- Execução acontece via **MCP real** (SDK oficial `mcp`, não um contrato só inspirado no protocolo). O Orquestrador é cliente MCP (`agent_catalog/mcp_client.py`).
- **Um executor para todas as skills:** toda skill, oficial ou criada por alguém, roda no mesmo servidor MCP (`agent_catalog/mcp_servers/skill_server.py`, com o `SkillExecutor`). O que muda de uma área para outra são as instruções da skill (persona) e as frases sobre a evidência. Antes eram cinco executores, de 86% a 90% iguais.
- Essa generalização é o que torna a extensibilidade plug-and-play barata: uma skill pode declarar qualquer área em texto livre, sem mudança no núcleo do Orquestrador.

## Pipeline RAG

Detalhes em [[Pipeline de IA|Pipeline-de-IA]].

- Ingestão de artefatos em `knowledge_chunks`, recuperação por similaridade de cosseno antes de cada chamada de modelo.
- **Sem `pgvector`/índice ANN** — retrieval roda em memória, adequado ao volume da PoC; limite conhecido, não permanente.
- **Escopo por comitê:** a busca vê a base global e os repositórios do comitê da solicitação, nunca os de outro comitê. Entre as áreas não há filtro: o domínio entra como viés de texto na consulta. Qualidade medida (Precision@3, Recall@3 e MRR) nas 10 áreas — ver [[Pipeline de IA|Pipeline-de-IA]].
- **Repositórios do comitê:** um membro adiciona um repositório público do GitHub; a indexação roda em segundo plano, lê o código em memória como texto, nunca o executa, e tem limites de tamanho e de arquivos.

## Avaliação humana e monitoramento

- Cada resposta de agente tem 👍/👎. O 👎 exige um motivo (incorreta, incompleta, fora do assunto, sem evidência). A avaliação só registra: não muda a resposta nem o Quality Gate.
- Prometheus e Grafana rodam 24h no Azure. O painel mostra requisições, latência, chamadas ao modelo, execuções por área, veredito do Quality Gate e a taxa de aprovação humana cruzada com a confiança declarada e o veredito.

As decisões, com contexto e custo de cada uma, estão em [docs/architecture/decisions.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/architecture/decisions.md).

## Limites arquiteturais (decisões deliberadas)

- Frontend nunca recebe chave de provedor de modelo.
- Token bruto de sessão só existe no cookie do navegador; banco guarda hash.
- Uma chamada de modelo não habilita executor nem altera permissões.
- A PoC atua em modo consultivo e read-only — nenhuma execução automática de tools ou publicação.
- A decisão final permanece sob responsabilidade humana (aprovação/rejeição com justificativa).

## Evolução prevista (módulos do RFC ainda sem extração própria)

`interaction_advisor/` e `traceability/` não têm módulo dedicado ainda; as responsabilidades já existem em `context_quality.py` e `OrchestrationEvent`. A orquestração já foi dividida em núcleo (`agent_skill_orchestration_service.py`), execução em segundo plano (`orchestration_runner.py`) e perguntas de acompanhamento (`follow_up_service.py`).
