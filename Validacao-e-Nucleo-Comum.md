# Validação e Núcleo Comum de Engenharia

A situação de cada requisito do portfólio, com a evidência, fica em [docs/requisitos-portfolio.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/requisitos-portfolio.md). Esta página resume.

## Núcleo comum de engenharia

O projeto atende às linhas de **IA** e de **Web Apps**.

- [x] **CI/CD**: [`ci.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/ci.yml) roda em todo push e PR. [`publish-images.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/publish-images.yml) publica as imagens, e o frontend sobe sozinho para o Azure Static Web Apps. O backend ainda precisa de um `az webapp restart` manual enquanto o segredo do webhook de deploy não estiver cadastrado. Os PRs passam por merge de colega.
- [x] **Análise estática e de segurança**: `ruff`, `mypy` e `tsc` no CI, mais o [SonarCloud](https://sonarcloud.io/project/overview?id=FlaviaAtonieli_multi-agent-ecosystem). Em 05/11/2026: quality gate OK, 0 bugs, 0 vulnerabilidades, nota A em confiabilidade, segurança e manutenibilidade, e 1,3% de duplicação.
- [x] **Wiki no GitHub**: você está nela.
- [x] **Monitoramento**: Prometheus e Grafana rodando 24h no Azure, com login, lendo o `/metrics` do backend protegido por token ([como foi montado](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/deployment/monitoring.md)). Em 13/11/2026 o painel leu a produção: backend no ar, 7 usuários, 12 skills ativas e 4 comitês.

O CI exige cobertura de 75% no backend e 25% no frontend. Os testes marcados com `llm` ficam de fora porque chamam a OpenRouter de verdade: rodar a cada push gastaria crédito e poderia falhar por instabilidade do provedor, não por bug.

## O que já foi validado

- **23/11/2026, no `main`:** 466 testes no backend, com 91% de cobertura, e 168 no frontend, com 60,8% das linhas. Migrations até `0024_clan_repositories`.
- **13/11/2026, em produção:** orquestração do Squad de Jogos (jogo da memória) com as 5 skills de jogos, e o Grafana lendo o backend.
- **07/11/2026:** limite do motor de sugestão por k-fold e repetição do conteúdo do modelo medidos.

- **05/11/2026, no `main`:** 359 testes no backend, com 85,9% de cobertura, e 146 no frontend, com 56,5% das linhas. Migrations até `0022_llm_params_embedding_cache`.
- **05/11/2026, em produção:** cadastro, login, contexto sem conteúdo barrado, interromper a execução, executar de novo, Quality Gate, revisão humana e a ajuda da auditoria. A IA rodou com um modelo gratuito. HTTPS, HSTS e CSP conferidos. [Evidência](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-production-validation.md).
- **05/11/2026, testes com IA real:** 25 dos 27 testes `llm` passaram com modelos gratuitos. [Evidência](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-real-llm-free-models.md).
- RAG com qualidade medida (Precision@3, Recall@3 e MRR) nas **10 áreas**: as 4 originais com o modelo de embeddings pago e as 10 com um modelo gratuito.
- Extensibilidade plug-and-play: cada domínio novo entrou sem mudar o núcleo do Orquestrador.

## Evidências detalhadas

- [Validação em produção (05/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-production-validation.md)
- [Testes com IA real em modelos gratuitos (05/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-real-llm-free-models.md)
- [Reprodutibilidade com temperature e seed (05/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-reproducibility.md)
- [Validação da fundação](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-foundation-validation.md)
- [Extensibilidade plug-and-play](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-plug-and-play-extensibility.md)
- [Medição de KPIs (M7)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-m7-kpi-measurement.md)
- [Qualidade do RAG (Código Legado)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-30-rag-quality-validation.md)
- [Qualidade do RAG nos 4 domínios originais](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-09-rag-multi-domain-quality-validation.md)
- [Qualidade do RAG nas 10 áreas (06/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-06-rag-ten-domains.md)
- [Batalha naval: duas etapas, 11 → 17 de 17 (06/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-06-batalha-naval.md)
- [Limite da sugestão por k-fold (07/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-07-suggestion-threshold-kfold.md)
- [Repetição do conteúdo do modelo (07/11/2026)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-07-content-repeatability.md)

## Gaps conhecidos

- As 6 áreas mais recentes só foram medidas com o modelo de embeddings gratuito.
- O chunking é uma janela de caracteres de tamanho fixo, inclusive no código dos repositórios.
- O texto do modelo não se repete palavra por palavra, mesmo com `temperature` e `seed` fixos; o conteúdo se repete em boa parte.
- A avaliação humana ainda tem poucas avaliações, só da equipe.
- Nenhuma revisão formal do GitHub (Approve) e nenhuma issue.
- A barreira de contexto vale só para o campo de contexto.

Ver o [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md) para o histórico completo.
