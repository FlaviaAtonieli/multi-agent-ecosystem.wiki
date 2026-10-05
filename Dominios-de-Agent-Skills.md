# Domínios de Agent Skills

O catálogo tem **10 domínios oficiais** hoje. Os 4 primeiros vieram da RFC original; os 6 seguintes foram adicionados em sequência, um por PR empilhada, como prova repetida de extensibilidade plug-and-play.

| # | Domínio (chave) | Nome | Analisa |
|---|---|---|---|
| 1 | `codigo_legado` | Código Legado | Dependências, regras de negócio implícitas, riscos em sistemas legados |
| 2 | `regras_negocio` | Regras de Negócio | Impacto de uma mudança nas regras de negócio vigentes |
| 3 | `arquitetura_software` | Arquitetura de Software | Impactos arquiteturais, acoplamento, riscos estruturais |
| 4 | `seguranca_informacao` | Segurança da Informação | Exposição de dados, controle de acesso, superfície de injeção |
| 5 | `qualidade_testes` | Qualidade e Testes | Cobertura de teste, lacunas em cenários críticos, testes flaky, risco de regressão |
| 6 | `observabilidade_monitoramento` | Observabilidade e Monitoramento | Log estruturado, métricas, alertas, risco de falha silenciosa |
| 7 | `performance_escalabilidade` | Performance e Escalabilidade | Padrões de consulta ineficientes (N+1), ausência de índice/cache/batching |
| 8 | `dados_privacidade` | Dados e Privacidade (LGPD) | Base legal, retenção, minimização de dados, direitos do titular |
| 9 | `infraestrutura_devops` | Infraestrutura e DevOps | Processo de deploy, infraestrutura como código, paridade de ambientes |
| 10 | `apis_integracoes` | APIs e Integrações | Versionamento, timeout/circuit breaker, risco de quebra de contrato |

## Como uma Agent Skill é registrada

Dois caminhos, ambos via `register_skill()`:

1. **Pela tela** (`POST /api/v1/agent-skills` — formulário assistido, ou `/agent-skills/import` — upload de `modelo.md`), restrito a `TECHNICIAN`/`ADMIN`. Sempre grava `owner_id` do criador.
2. **Seed idempotente** (`app/db/seed_agent_skills.py`): garante as Agent Skills OFFICIAL dos 6 domínios novos sem exigir cadastro manual repetido — roda com `owner_id` de um usuário `ADMIN` existente, pula se a skill do domínio já existe.

## Visibilidade

| Visibilidade | Quem enxerga/executa |
|---|---|
| `OFFICIAL` (padrão) | Qualquer usuário autenticado |
| `PRIVATE` | Só o dono + `ADMIN` |
| `CLAN` | Membros do clã (`clan_id`) associado |

## Extensibilidade: o que muda ao adicionar um domínio novo

Checklist real, usado nos 6 domínios mais recentes:

1. `contracts.py` (`AgenteEmissor.dominio`) e `manifest.py` (`DomainLiteral`, aliases, `DOMAIN_LABELS`) — um `Literal` novo.
2. Corpus RAG real em `app/rag/fixtures/<domínio>/` — documentos fictícios mas tecnicamente realistas, indexados e recuperados de verdade (sem mock) pelo mesmo pipeline dos domínios originais.
3. Entrada nova em `seed_agent_skills.py` (nome, objetivo, `persona_instructions`).
4. Rótulo/opção no frontend (`agentSkillsApi.ts`, `shared.tsx`, `AgentSkillCreatePage.tsx`, `AgentSkillsPage.tsx`).
5. Teste de execução real de ponta a ponta (ingestão real + retrieval real + chamada real ao OpenRouter).

**Nenhuma mudança no núcleo do Orquestrador** (`orchestration_service.py`, `agent_skill_orchestration_service.py`, `quality_gate/service.py`) foi necessária pra nenhum dos 6 domínios — a prova de extensibilidade que o RFC (§5.5, critério 7) pede.

## Achado arquitetural: executor genérico, não dedicado

Existem classes `SkillExecutor` dedicadas por domínio (`LegacyCodeSkillExecutor`, `BusinessRulesSkillExecutor`, `ArchitectureSkillExecutor`, `SecuritySkillExecutor`) e servidores MCP próprios em `agent_catalog/mcp_servers/` — mas eles só são selecionados para uma skill com `owner_id=None`, caminho que nenhum endpoint da API cria. **Toda** Agent Skill, inclusive as 10 oficiais, roda hoje pelo `GenericSkillExecutor`, orientado pelo `persona_instructions` do manifesto. Ver [[Arquitetura]] para mais contexto.
