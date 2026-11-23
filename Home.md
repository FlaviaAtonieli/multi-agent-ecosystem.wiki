# Flav.IA — Plataforma de Orquestração de Agentes

Projeto acadêmico **Arquitetura de Integração de Agentes Especialistas em Ambientes Corporativos**.

Uma arquitetura modular para registrar, selecionar, coordenar e auditar capacidades especializadas (Agent Skills). A Prova de Conceito usa solicitações técnicas como entrada e mantém o vínculo entre contexto, decisões, chamadas de modelo e eventos por meio de um `Trace ID` — do pedido inicial até a resposta final consolidada.

Cada solicitação é respondida pelas Agent Skills de um **comitê** (o grupo de especialistas escolhido), e cada skill roda isolada, como servidor MCP. A resposta passa pelo Quality Gate e, quando preciso, por revisão humana. O comitê pode ter repositórios públicos do GitHub como base de conhecimento, e cada resposta de agente pode ser avaliada como útil ou não útil.

## Links rápidos

- [Repositório no GitHub](https://github.com/FlaviaAtonieli/multi-agent-ecosystem)
- [README](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/README.md)
- [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md)
- [Status do CI](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/actions/workflows/ci.yml)
- [Documentação da API (OpenAPI)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/api/README.md)
- [Situação dos requisitos do portfólio](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/requisitos-portfolio.md)
- [Decisões de arquitetura](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/architecture/decisions.md)
- [Grafana em produção](https://multi-agent-ecosystem-monitor.azurewebsites.net) (pede login)

## O que ainda não faz parte da base

- Seleção automática de skills: o motor de sugestão só sugere, quem escolhe é a pessoa, dentro do comitê.
- Grafo do código dos repositórios e Agente do Repositório (trabalho futuro, desenhado no Apêndice J da RFC).
- Publicação automática de artefatos.
- Extração de texto de anexos binários (PDF, DOCX) — só texto puro (UTF-8) é aceito hoje.

> Até novembro de 2026, o comitê se chamava **clã**. No código, no banco e na API o nome continua `clan`.

> O RFC acadêmico permanece como a especificação principal do projeto. Este Wiki e os documentos do repositório registram o que já foi implementado e as limitações conhecidas da PoC.
