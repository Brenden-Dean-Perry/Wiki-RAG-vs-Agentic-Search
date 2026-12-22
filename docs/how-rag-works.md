[Home](../README.md)

# How RAG works

RAG answers from passages it finds in an index built in advance. If the right passage isn’t retrieved, the model never sees it, so most quality work goes into retrieval.

![RAG pipeline. Ahead of time: documents, split into chunks, embed each chunk, index. On each question: embed the question, search the index and rerank, then the model answers.](../images/rag-pipeline.png)

## Two ways to match text

| Method | How it matches | Good at | Misses |
| --- | --- | --- | --- |
| Embeddings (vector search) | Compares meaning | “Can I bring my dog?” finding a pet policy | Exact codes and rare names |
| BM25 (keyword search) | Scores shared words, weighting rare ones | Error codes, part numbers, surnames | Synonyms and paraphrase |
| Hybrid | Runs both and merges the rankings | Mixed, real-world questions | More to run and tune |

Hybrid is a sound default because the two methods fail on different questions. A common way to merge them is reciprocal rank fusion, which rewards passages that rank high on either list.

## How to improve a weak RAG system

1. **Read the retrieved passages first.** If the answer isn’t in them, changing the model or the prompt won’t help.
2. **Add keyword search** if you only have embeddings.
3. **Give each chunk its context.** Anthropic’s contextual retrieval adds a short note to every chunk saying where it came from.
4. **Rerank.** Fetch many candidates, then use a second model to keep the best.
5. **Filter by metadata,** such as date, department or product, before ranking.

In [Anthropic’s 2024 tests](https://www.anthropic.com/engineering/contextual-retrieval), steps 2 to 4 cut the rate of failed retrievals from 5.7% to 1.9%:

| Setup | Failed retrievals (top 20 chunks) | Reduction |
| --- | --- | --- |
| Baseline | 5.7% |  |
| Contextual embeddings | 3.7% | 35% |
| + contextual BM25 | 2.9% | 49% |
| + reranking | 1.9% | 67% |

## Where RAG breaks

- **Lost context:** a chunk says “the fee doubles after 30 days” but not which contract it belongs to.
- **Stale index:** a policy changed this morning and the index still holds last night’s copy.
- **Linked questions:** “Which suppliers of our top customer missed their targets?” needs one answer before the next search can start.
- **Whole-set questions:** “How many contracts mention arbitration?” can’t be answered from the top 20 passages.
- **Leaked permissions:** an index that ignores the source system’s access rules can show people text they shouldn’t see.

---

Previous: [Overview](../README.md) | Next: [Types of RAG](types-of-rag.md)
