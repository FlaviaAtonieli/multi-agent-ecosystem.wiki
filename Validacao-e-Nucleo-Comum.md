# Validação e Núcleo Comum de Engenharia

## Núcleo comum de engenharia

Checklist exigido pela rubrica acadêmica (PAC VIII), independente da trilha escolhida (IA vs. Web Apps):

- [x] **CI/CD** — [`.github/workflows/ci.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/ci.yml), roda em todo push/PR. [Status atual](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/actions/workflows/ci.yml).
- [x] **Análise estática no pipeline** — `ruff check` + `mypy` (backend) e `tsc -b` + `vite build` (frontend), como etapas do mesmo workflow de CI.
- [x] **Wiki no GitHub** — você está nela.
- [ ] **Monitoramento/observabilidade** — próximo item planejado (Prometheus + Grafana via `docker-compose`).

A suíte de testes do backend fica **fora do CI** de propósito: chama a OpenRouter de verdade, sem mock — rodar a cada push gastaria crédito real e poderia ficar vermelho por instabilidade do provedor gratuito, não por bug de código. Continua rodando localmente antes de cada PR (ver [[Como Rodar Localmente|Como-Rodar-Localmente]]).

## O que já foi validado

- 112 testes automatizados do backend, 100% reais (sem mock) — toda chamada de LLM nos testes é uma chamada real à OpenRouter.
- Pipeline RAG com qualidade medida (Precision@k/Recall@k/MRR) nos **4 domínios originais** de Agent Skill, com bases de conhecimento co-indexadas. Os 6 domínios adicionados depois (ver [[Domínios de Agent Skills|Dominios-de-Agent-Skills]]) têm retrieval genuinamente funcional (ingestão e recuperação reais), mas ainda sem essa validação formal estendida — gap conhecido, não escondido.
- Extensibilidade plug-and-play comprovada repetidamente: cada domínio novo acoplado sem alteração do núcleo do Orquestrador.
- Autenticação por sessão opaca, CSRF, RBAC por endpoint, migrations Alembic até `0013_clans`.

## Evidências detalhadas

- [Validação da fundação](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-foundation-validation.md)
- [Extensibilidade plug-and-play](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-plug-and-play-extensibility.md)
- [Medição de KPIs (M7)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-m7-kpi-measurement.md)
- [Qualidade do RAG (Código Legado)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-30-rag-quality-validation.md)
- [Qualidade do RAG nos 4 domínios originais](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-09-rag-multi-domain-quality-validation.md)

## Gaps conhecidos, não escondidos

- Validação formal de qualidade de RAG não estendida aos 6 domínios mais recentes.
- Chunking é janela de caracteres de tamanho fixo — sem método estatístico/NLP mais elaborado.
- Monitoramento/observabilidade do próprio projeto (distinto do domínio "Observabilidade e Monitoramento" do catálogo, que analisa *outros* sistemas) ainda não implementado.
- Código em texto livre (síntese consolidada) sem botão de copiar/baixar — só `descobertas_tecnicas[].trecho_referenciado` estruturado tem esse recurso hoje.

Ver [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md) para o histórico completo de mudanças, decisões e o contexto de cada uma.
