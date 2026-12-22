[Home](../README.md)

# Evidence

Published tests point the same way: agentic file search does well on small collections, ranked search wins on large ones, and an agent using ranked search does best at scale. Each test has limits, so run your own on real questions.

## Agent plus ranked search wins at scale

[Xu et al. (2026)](https://huggingface.co/papers/2607.26497.md) tested methods on collections growing from 1,144 to 511,959 documents.

| Method | Score, 1,144 docs | Score, 511,959 docs |
| --- | --- | --- |
| Agent with BM25 search tool (150-question subset) | 90.1 | 69.4 |
| BM25 keyword RAG | 74.7 | 50.5 |
| Agent on raw files | 77.4 | 30.7 |
| Embedding RAG | 58.1 | 29.9 |

- **Crossover:** BM25 overtook the raw-file agent at about 10 million tokens of text.
- **Cost, small collection:** the raw-file agent used about 226,000 tokens per question, against 5,800 for BM25.
- **Cost, full collection:** adding ranked search cut the agent from about 895,000 tokens per question to 101,000.

The top row comes from a 150-question subset and the others from all 500 questions, so compare it with care. On that same subset, the raw-file agent scored 36.9 on the full collection. The small-collection gap between 77.4 and 74.7 is within the margin of error. The test used one model and a synthetic company dataset.

## Agents were more accurate but slower on a few papers

[LlamaIndex (2026)](https://www.llamaindex.ai/blog/did-filesystem-tools-kill-vector-search) compared a file-searching agent with hybrid RAG on five research papers and five questions.

|  | RAG | Agent |
| --- | --- | --- |
| Average time | 7.36 s | 11.17 s |
| Correctness (0 to 10) | 6.4 | 8.4 |
| Relevance (0 to 10) | 8.0 | 9.6 |

With 100 and 1,000 documents, RAG became faster and slightly more correct. Five questions is a very small sample, and LlamaIndex sells retrieval tools.

## How to test your own case

1. Collect 30 to 50 real questions with known answers and sources.
2. Include exact lookups, vague wording, linked questions, and some with no answer in the data.
3. Score retrieval separately: did the right source turn up at all?
4. Record correctness, time and tokens for each method.
5. Repeat at the collection size you expect in a year.

---

Previous: [What AI platforms use](ai-platforms.md) | Next: [Glossary](glossary.md)
