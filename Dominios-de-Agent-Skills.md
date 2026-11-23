# Domínios de Agent Skills

O catálogo tem **10 áreas oficiais**, e uma skill também pode declarar qualquer outra área em texto livre, como "Contabilidade". As 4 primeiras vieram da RFC original; as 6 seguintes foram adicionadas em sequência, como prova repetida de extensibilidade plug-and-play.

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

1. **Pela tela** (`POST /api/v1/agent-skills`, com formulário assistido, ou `/agent-skills/import`, com upload de `modelo.md`), por qualquer usuário autenticado. Sempre grava `owner_id` do criador.
2. **Seed idempotente** (`app/db/seed_agent_skills.py`): garante as 10 skills oficiais. As 4 originais ficam sem dono; as outras 6 pertencem à conta inicial. Todas rodam no mesmo executor. Pula a área que já tem skill oficial.

## Visibilidade

| Visibilidade | Quem enxerga/executa |
|---|---|
| `OFFICIAL` (padrão) | Qualquer usuário autenticado |
| `PRIVATE` | Só o dono |
| `CLAN` | Membros do comitê (`clan_id`) associado |

## Extensibilidade: o que muda ao adicionar uma área nova

**Basta criar a skill pela tela e digitar a área.** Ela roda no servidor genérico, guiada pela persona, sem mudança no código.

Para a área ter evidências próprias, o comitê pode adicionar um repositório público do GitHub, que vira base de conhecimento só daquele comitê. Sem isso, a skill conta com a base global de exemplo e com os anexos da solicitação.

**Nenhuma mudança no núcleo do Orquestrador** foi necessária para nenhuma das áreas adicionadas: é a prova de extensibilidade prevista na RFC (§5.5).

## Um executor para todas

Toda skill roda no mesmo servidor MCP (`skill_server.py`, com o `SkillExecutor`). O que muda entre as áreas são as instruções da skill e as frases sobre a evidência, guardadas como dados.
