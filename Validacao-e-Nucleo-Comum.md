# Validação e Núcleo Comum de Engenharia

## Núcleo comum de engenharia

Checklist exigido pela rubrica acadêmica para todas as linhas de projeto. Este projeto atende às linhas de **IA** e de **Web Apps**.

- [x] **CI/CD** — [`ci.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/ci.yml) em todo push e PR, e [`publish-images.yml`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/.github/workflows/publish-images.yml) com o deploy do backend. [Status atual](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/actions/workflows/ci.yml).
- [ ] **Análise estática de código e segurança** — `ruff`, `mypy` e `tsc` rodam no CI. Falta a análise de segurança.
- [x] **Wiki no GitHub** — você está nela.
- [ ] **Monitoramento** — Prometheus, Grafana, painel e alertas [prontos](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/monitoring.md) e testados contra um backend local. Falta ligar a leitura do backend em produção.

O CI roda os testes e exige cobertura de 75% no backend e 25% no frontend. Só os 26 testes do backend marcados com `llm` ficam de fora, porque chamam a OpenRouter de verdade: rodar a cada push gastaria crédito real e poderia ficar vermelho por instabilidade do provedor, não por bug de código.

## O que já foi validado

- 03/11/2026: 152 testes no backend, com 80% de cobertura, e 99 no frontend, com 48%. Os testes marcados com `llm` ainda não foram executados com o modelo padrão atual.
- Pipeline RAG com qualidade medida (Precision@k/Recall@k/MRR) nos **4 domínios originais** de Agent Skill, com bases de conhecimento co-indexadas. Os 6 domínios adicionados depois (ver [[Domínios de Agent Skills|Dominios-de-Agent-Skills]]) têm retrieval genuinamente funcional (ingestão e recuperação reais), mas ainda sem essa validação formal estendida — gap conhecido, não escondido.
- Extensibilidade plug-and-play comprovada repetidamente: cada domínio novo acoplado sem alteração do núcleo do Orquestrador.
- Autenticação por sessão opaca, CSRF, controle de acesso por propriedade, migrations Alembic até `0018_password_reset`.

## Evidências detalhadas

- [Validação da fundação](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-foundation-validation.md)
- [Extensibilidade plug-and-play](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-plug-and-play-extensibility.md)
- [Medição de KPIs (M7)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-m7-kpi-measurement.md)
- [Qualidade do RAG (Código Legado)](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-30-rag-quality-validation.md)
- [Qualidade do RAG nos 4 domínios originais](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-09-rag-multi-domain-quality-validation.md)

## Gaps conhecidos, não escondidos

- Validação formal de qualidade de RAG não estendida aos 6 domínios mais recentes.
- Chunking é janela de caracteres de tamanho fixo — sem método estatístico/NLP mais elaborado.
- Monitoramento ainda não lê o backend em produção.
- Código em texto livre (síntese consolidada) sem botão de copiar/baixar — só `descobertas_tecnicas[].trecho_referenciado` estruturado tem esse recurso hoje.

Ver [CHANGELOG](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/CHANGELOG.md) para o histórico completo de mudanças, decisões e o contexto de cada uma.
