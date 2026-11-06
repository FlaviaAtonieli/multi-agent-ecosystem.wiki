# Flav.IA — Multi-Agent Ecosystem

Projeto acadêmico **Arquitetura de Integração de Agentes Especialistas em Ambientes Corporativos**.

Uma arquitetura modular para registrar, selecionar, coordenar e auditar capacidades especializadas (Agent Skills). A Prova de Conceito usa solicitações técnicas como entrada e mantém o vínculo entre contexto, decisões, chamadas de modelo e eventos por meio de um `Trace ID` — do pedido inicial até a resposta final consolidada.

## Por onde começar

| Página | O que tem |
|---|---|
| [[Arquitetura]] | Componentes do sistema (Orquestrador, Agent Skills, RAG, Quality Gate, Model Gateway) e como se conectam |
| [[Como Rodar Localmente|Como-Rodar-Localmente]] | Setup passo a passo com Docker Compose |
| [[Domínios de Agent Skills|Dominios-de-Agent-Skills]] | As 10 áreas oficiais, área livre, visibilidade (OFFICIAL/PRIVATE/CLAN), extensibilidade plug-and-play |
| [[Pipeline de IA|Pipeline-de-IA]] | Do dado à resposta: dados sintéticos, RAG, modelo, Quality Gate e medições |
| [[Segurança|Seguranca]] | Controles implementados e limitações conhecidas |
| [[Validação e Núcleo Comum|Validacao-e-Nucleo-Comum]] | O que já foi validado (testes, RAG, KPIs) e o checklist de núcleo comum de engenharia (CI/CD, Wiki, análise estática, monitoramento) |

## Links rápidos

- [Repositório no GitHub](https://github.com/FlaviaAtonieli/multi-agent-ecosystem)
- [README](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/README.md)
- [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md)
- [Status do CI](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/actions/workflows/ci.yml)
- [Documentação da API (OpenAPI)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/api/README.md)
- [Situação dos requisitos do portfólio](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/requisitos-portfolio.md)

## O que ainda não faz parte da base

- Seleção automática de skills: o motor de sugestão só sugere, quem escolhe é a pessoa, dentro do clã.
- Publicação automática de artefatos.
- Extração de texto de anexos binários (PDF, DOCX) — só texto puro (UTF-8) é aceito hoje.

> O RFC acadêmico permanece como a especificação principal do projeto. Este Wiki e os documentos do repositório registram o que já foi implementado e as limitações conhecidas da PoC.
