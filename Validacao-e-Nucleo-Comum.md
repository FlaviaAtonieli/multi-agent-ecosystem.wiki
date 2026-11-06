# Validação e Núcleo Comum de Engenharia

A situação de cada requisito do portfólio, com a evidência, fica em [docs/requisitos-portfolio.md](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/requisitos-portfolio.md). Esta página resume.

## Núcleo comum de engenharia

O projeto atende às linhas de **IA** e de **Web Apps**.

- [x] **CI/CD**: [`ci.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/ci.yml) roda em todo push e PR. [`publish-images.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/publish-images.yml) publica as imagens, e o frontend sobe sozinho para o Azure Static Web Apps. O backend ainda precisa de um `az webapp restart` manual enquanto o segredo do webhook de deploy não estiver cadastrado.
- [x] **Análise estática e de segurança**: `ruff`, `mypy` e `tsc` no CI, mais o [SonarCloud](https://sonarcloud.io/project/overview?id=FlaviaAtonieli_multi-agent-ecosystem). Em 05/11/2026: quality gate OK, 0 bugs, 0 vulnerabilidades, nota A em confiabilidade, segurança e manutenibilidade, e 1,3% de duplicação.
- [x] **Wiki no GitHub**: você está nela.
- [ ] **Monitoramento**: Prometheus, Grafana, painel e alertas [prontos](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/deployment/monitoring.md) e testados contra um backend local. Em produção, falta liberar o caminho `/metrics` na autenticação do App Service.

O CI exige cobertura de 75% no backend e 25% no frontend. Os testes marcados com `llm` ficam de fora porque chamam a OpenRouter de verdade: rodar a cada push gastaria crédito e poderia falhar por instabilidade do provedor, não por bug.

## O que já foi validado

- **05/11/2026, no `main`:** 359 testes no backend, com 85,9% de cobertura, e 146 no frontend, com 56,5% das linhas. Migrations até `0022_llm_params_embedding_cache`.
- **05/11/2026, em produção:** cadastro, login, contexto sem conteúdo barrado, interromper a execução, executar de novo, Quality Gate, revisão humana e a ajuda da auditoria. A IA rodou com um modelo gratuito. HTTPS, HSTS e CSP conferidos. [Evidência](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-production-validation.md).
- **05/11/2026, testes com IA real:** 25 dos 27 testes `llm` passaram com modelos gratuitos. [Evidência](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-real-llm-free-models.md).
- RAG com qualidade medida (Precision@k, Recall@k e MRR) nos **4 domínios originais**. Os outros 6 domínios têm recuperação funcionando, mas sem essa medição.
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

## Gaps conhecidos

- A qualidade do RAG não foi medida nos 6 domínios mais recentes.
- O chunking é uma janela de caracteres de tamanho fixo.
- O monitoramento ainda não lê o backend em produção.
- O texto do modelo não se repete, mesmo com `temperature` e `seed` fixos.
- A barreira de contexto vale só para o campo de contexto.

Ver o [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md) para o histórico completo.
