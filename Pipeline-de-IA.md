# Pipeline de IA

Este documento descreve como a IA funciona no projeto, do dado até a resposta entregue ao usuário, e quais resultados foram medidos. A abordagem é um **modelo generativo com RAG** (*Retrieval-Augmented Generation*): antes de cada análise, o sistema busca trechos relevantes em uma base de conhecimento e os entrega ao modelo de linguagem como contexto.

A IA não é só um prompt enviado a uma API. As respostas passam por recuperação de conhecimento, contrato de saída validado, avaliação pelo Quality Gate e, quando necessário, revisão humana.

```text
Documentos da base        Solicitação do usuário
       |                           |
 1. Chunking e embeddings    2. Pré-processamento (mascaramento e limite)
       |                           |
       v                           v
 knowledge_chunks  <------  3. Recuperação (similaridade de cosseno, top 3)
                                   |
                            4. Modelo de linguagem (uma chamada por Agent Skill)
                                   |
                            5. Saída validada pelo contrato
                                   |
                            6. Quality Gate
                                   |
                     aprovada /            \ requer revisão
                  resposta entregue      revisão humana
```

## 1. Dados e indexação

**Fonte:** 22 documentos em [`backend/app/rag/fixtures/`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/rag/fixtures/), como código, políticas, notas de arquitetura, auditorias e relatos de incidente. Eles descrevem um sistema legado de limite de crédito.

**Os dados são sintéticos.** Todos os documentos foram escritos para este projeto e giram em torno de um sistema fictício. A base não usa um dataset pronto.

**Por que dados sintéticos:**

- Código e documentação internos de uma empresa costumam ser confidenciais e podem conter dados pessoais, o que traria risco de privacidade e de LGPD para uma Prova de Conceito.
- Com um sistema conhecido, é possível escrever um gabarito do que deveria ser recuperado e medir o resultado.
- Os mesmos documentos podem ser usados de novo, o que permite repetir as medições.

**Código real:** além da base global, cada comitê pode adicionar repositórios públicos do GitHub. O código é lido como texto, dividido nas mesmas janelas e indexado só para aquele comitê.

**Limitação:** os resultados mostram o comportamento do pipeline nesses documentos, não em um ambiente corporativo real. Na medição de setembro, os documentos e o gabarito de três áreas foram escritos juntos, o que pode favorecer o resultado.

**Indexação** ([`ingestion.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/rag/ingestion.py) e [`seed_knowledge_base.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/db/seed_knowledge_base.py)):

| Etapa | Implementação | Justificativa |
|---|---|---|
| Chunking | Janelas de 800 caracteres, com 100 de sobreposição | Simples e suficiente para documentos pequenos. A sobreposição reduz o corte de uma informação ao meio |
| Embeddings | `openai/text-embedding-3-small`, pela OpenRouter | Modelo pronto e de baixo custo. O projeto não treina modelo próprio |
| Armazenamento | Tabela `knowledge_chunks` no PostgreSQL | Dispensa um banco vetorial no volume da Prova de Conceito |

## 2. Pré-processamento da solicitação

Antes de qualquer chamada externa, [`llm/security.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/llm/security.py) mascara tokens, chaves, senhas e e-mails e aplica o limite de tamanho. O banco guarda hashes SHA-256 da entrada e da saída, e não o conteúdo integral, por padrão.

## 3. Recuperação

[`retriever.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/rag/retriever.py) gera o embedding da consulta (problema, objetivo, contexto e nome da área), calcula a similaridade de cosseno com todos os trechos e devolve os 3 melhores.

- **Escopo por comitê:** entram a base global e os repositórios do comitê da solicitação, nunca os de outro comitê.
- **Sem filtro por área:** dentro desse escopo, todos os trechos competem no mesmo ranking, e o nome da área só influencia o texto da consulta.
- **Sem índice vetorial:** a busca percorre todos os trechos em memória. Funciona no volume atual, mas não escala para uma base grande.

## 4. Modelo de linguagem

Cada Agent Skill é chamada por meio do protocolo MCP e faz uma chamada à OpenRouter, com as instruções da skill, os trechos recuperados e a solicitação. O modelo padrão é `openai/gpt-5-mini`, escolhido depois que o modelo gratuito anterior saiu do catálogo. O usuário escolhe outro entre os permitidos em `LLM_ALLOWED_MODELS`.

## 5. Pós-processamento

- **Contrato de saída:** a resposta precisa seguir um JSON Schema estrito e é validada com Pydantic.
- **Nível de confiança:** cada skill define um nível (`ALTO`, `MEDIO` ou `BAIXO`) a partir da evidência disponível. Sem nenhum trecho recuperado, por exemplo, a confiança é `BAIXO`.
- **Quality Gate** ([`quality_gate/service.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/quality_gate/service.py)): regras explícitas, sem um segundo modelo julgando. Reprova com confiança baixa ou divergência entre skills da mesma área, e confiança média exige revisão humana.
- **Revisão humana:** quando o Quality Gate não aprova, a pessoa aprova ou rejeita com justificativa. A PoC só faz recomendações e não altera nenhum sistema.
- **Rastreabilidade:** cada etapa vira um evento na linha do tempo, ligado ao `Trace ID`.

## 6. Validação

A qualidade da recuperação foi medida com um gabarito manual, usando Precision@3, Recall@3 e MRR ([`evaluation.py`](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/backend/app/rag/evaluation.py)). Este tipo de pipeline não treina modelo, então k-fold e holdout não se aplicam à recuperação: a técnica adequada é comparar o que foi recuperado com o gabarito. O único número ajustado com dados, o limite do motor de sugestão, foi escolhido por k-fold: acurácia balanceada média de 0,958 nas partes que não participaram da escolha, com o modelo de embeddings gratuito ([medição](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-07-suggestion-threshold-kfold.md)).

| Área | Perguntas | Precision@3 | Recall@3 | MRR |
|---|---:|---:|---:|---:|
| Código Legado | 8 | 0,479 | 0,750 | 0,875 |
| Regras de Negócio | 5 | 0,467 | 1,000 | 1,000 |
| Arquitetura de Software | 5 | 0,567 | 0,900 | 0,900 |
| Segurança da Informação | 5 | 0,767 | 1,000 | 1,000 |

Fonte: [medição de 21/09/2026](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-09-rag-multi-domain-quality-validation.md). `test_retrieval_quality_against_ground_truth` falha se a qualidade cair abaixo dos limites fixados.

As outras 6 áreas foram medidas em 06/11/2026 com um modelo de embeddings gratuito ([tabela completa](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/architecture/ai-pipeline.md)).

**Avaliação humana:** cada resposta de agente pode ser marcada como útil ou não útil, com motivo, e o Grafana mostra a taxa de aprovação por área, por confiança declarada e o que passou pelo Quality Gate sem ser útil. É a percepção de quem usou, não uma acurácia contra gabarito, e por enquanto tem poucas avaliações.

**O que ainda não foi medido:**

- As 6 áreas mais recentes com o modelo de embeddings pago.
- A qualidade da resposta final com volume de avaliações humanas.
- Os KPIs da RFC com o código e o modelo atuais. A [rodada de agosto](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-08-m7-kpi-measurement.md) usou um modelo gratuito e execução em sequência.

## Reprodutibilidade

| Etapa | Repetir dá o mesmo resultado? |
|---|---|
| Chunking e ranking dos trechos | Sim, com os mesmos embeddings |
| Métricas de recuperação | Sim, desde que o provedor mantenha o modelo de embeddings: mesmo gabarito e mesmos documentos |
| Quality Gate | Sim, para as mesmas respostas das skills |
| Texto gerado pelo modelo | **Não.** Desde 05/11/2026 o projeto fixa `temperature=0` e `seed=42` e guarda os dois em cada chamada, mas a [medição](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-05-reproducibility.md) teve 4 respostas diferentes em 4 tentativas, em 3 modelos gratuitos |
| Embeddings | Sim. Ficam em cache no banco (`embedding_cache`), então o mesmo texto recebe sempre o mesmo vetor |
| Conteúdo gerado pelo modelo | **Em boa parte.** O texto muda, mas as repetições têm similaridade média de 0,79 a 0,84 entre si, contra no máximo 0,50 com a resposta a outra pergunta ([medição](https://github.com/FlaviaAtonieli/multi-agent-ecosystem/blob/main/docs/validation/evidence/2026-11-07-content-repeatability.md)) |

Para repetir as medições, rode os testes marcados com `llm` (ver README). Eles exigem uma `OPENROUTER_API_KEY` real e geram custo.

## Ética e privacidade

- Dados pessoais são mascarados antes de sair do sistema, e o conteúdo integral não é guardado por padrão.
- A base de conhecimento não contém dados de pessoas reais.
- O usuário pode excluir a própria conta.
- O modelo não decide sozinho: a responsabilidade pela decisão continua humana (RFC, seção 6.5).

## Limitações conhecidas

- O chunking não considera a estrutura do texto, então um trecho pode cortar uma função ou um parágrafo.
- A base global é compartilhada entre as áreas. Uma skill de outra área, como contabilidade, conta com os anexos da solicitação e com os repositórios do comitê.
- Os repositórios entram como janelas de texto, sem a estrutura do código. O grafo do código é trabalho futuro.
- Os anexos só aceitam texto puro, sem PDF ou DOCX.
- O modelo às vezes ignora um pedido explícito de arquivos: com o modelo gratuito e trechos reais da base, isso aconteceu em 2 de 13 tentativas (05/11/2026). Por isso o Quality Gate manda para revisão humana quando os arquivos pedidos não vêm. O prompt também reforça a instrução, mas a medição não mostrou diferença: 8 de 8 com o prompt antigo e 8 de 8 com o novo.
