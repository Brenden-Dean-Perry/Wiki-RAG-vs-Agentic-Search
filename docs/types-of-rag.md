[Home](../README.md)

# Types of RAG and where the lines are

In the broad sense, RAG is any system that looks something up and gives it to a model before the model answers. Agentic search fits that definition. In everyday use, “RAG” usually means the narrower version: a fixed pipeline over an index of text chunks.

Most named types differ on two questions: who steers the retrieval, and what gets searched.

![Grid of RAG types by who steers (fixed steps, steps with checks, the model) and what is searched (indexed text, graphs and records, live sources).](../images/types-of-rag.png)

This grid is a simplification for this wiki, not an industry standard. Real systems often sit in more than one box, and vendors use the names loosely.

## Common types

| Type | How it works | Good for | Watch out for |
| --- | --- | --- | --- |
| Naive RAG | Split, embed, fetch the closest chunks, answer | Prototypes, simple questions | Misses exact terms, no recovery from a bad search |
| Hybrid RAG | Adds keyword search beside embeddings | Most document Q&A | Two rankings to merge and tune |
| Advanced RAG | Adds fixed steps such as query rewriting, chunk context and reranking | Production quality | Every question pays for every step |
| Modular RAG | Builds the pipeline from swappable parts, sometimes with routing | Several sources or question types | A design style more than a method |
| GraphRAG | Extracts entities and links into a graph, then summarizes groups of them | “What are the main themes?” across a whole collection | Costly to build and refresh |
| Adaptive RAG | A classifier picks no retrieval, one search or several | Mixed easy and hard questions | A wrong label sends the question down the wrong path |
| Corrective RAG (CRAG) | Grades the results and turns to web search if they are weak | Collections with gaps | Web fallback may break data rules |
| Self-RAG | A trained model decides when to retrieve and critiques its own draft | Research, high-accuracy work | The original method needs a specially trained model |
| Agentic RAG | The model plans, picks tools, and repeats as needed | Multi-step questions | More tokens and time, less predictable |
| Multimodal RAG | Also retrieves images, tables or page scans | Slides, diagrams, scanned files | Harder to index and check |

The types stack. A single product might use hybrid search with reranking as the tool inside an agentic loop.

## Terms that get mixed up

| Terms | The difference |
| --- | --- |
| Vector search and RAG | Vector search is one way to find text. RAG is finding text **and** having a model answer from it. RAG can run on keywords alone. |
| Agentic RAG and agentic search | Both let the model steer. “Agentic RAG” usually means an agent calling a prepared index. “Agentic search” usually means an agent exploring live files, the web or apps. Many people use them interchangeably. |
| Advanced RAG and agentic RAG | Advanced RAG runs more steps in a set order. Agentic RAG lets the model choose the steps. |
| Knowledge graph and GraphRAG | A knowledge graph is the data. GraphRAG uses one to answer questions. |
| Palantir’s ontology-augmented generation | RAG over business objects and links, not only text chunks. |
| Long context | Skips retrieval and puts everything in the prompt. It isn’t RAG, and it’s often the simplest choice for small collections. |
| Fine-tuning | Changes the model’s behavior through training. RAG changes what the model reads. Fine-tuning is a poor way to keep facts current. |
| Tool use and MCP | Ways for a model to call other systems. Agentic search depends on tool use, but a tool can also send email or edit files. |
| Deep research | Agentic search run for longer, usually across many web pages, ending in a report. |

## One question, five approaches

Question: “Which customers hit by the March outage have contracts up for renewal next quarter?”

| Approach | What happens |
| --- | --- |
| Naive RAG | Fetches passages about the outage and about renewals. Nothing connects the two lists, so the answer is likely partial. |
| Advanced RAG | Fetches better passages, but still in one pass. |
| GraphRAG | Can link outage, customer and contract if all three were extracted into the graph. |
| Agentic RAG | Searches for the outage, reads the customer names, then searches for each contract. |
| Agentic querying | Gets the affected accounts from the incident system, then filters contracts by date. This is the most reliable option if both live in databases. |

For “What is our refund policy?”, the order flips. Hybrid RAG answers well in one step, and an agent adds cost for little gain.

## What the extra control costs

[A 2026 comparison](https://arxiv.org/pdf/2601.07711) tested a fixed pipeline with rewriting and reranking against an agentic version. The agentic one used 3.3 times the input tokens on average and took 1.5 times as long. Neither won everywhere: the agent rewrote queries better, while the fixed pipeline’s reranker chose better documents.

Start with the simplest type that answers your real questions, and move down the grid only when you can name the failure you’re fixing.

## Five questions that cut through the label

When a vendor or colleague says “we use RAG”, ask:

1. What is searched: chunks, a graph, database records or live files?
2. How is it matched: keywords, embeddings, both, or exact queries?
3. Who decides the next search: fixed code, a check, or the model?
4. Can it search again after a poor result, and when does it stop?
5. How fresh is the data, and whose permissions apply?

## Where the names come from

- **RAG:** [Lewis et al., 2020](https://arxiv.org/abs/2005.11401), who paired a language model with a vector index of Wikipedia.
- **Naive, advanced and modular RAG:** [Gao et al., 2023](https://arxiv.org/abs/2312.10997), a survey that popularized the three stages.
- **GraphRAG:** [Edge et al., 2024](https://arxiv.org/pdf/2404.16130), from Microsoft.
- **Self-RAG:** [Asai et al., 2023](https://arxiv.org/pdf/2310.11511).
- **Corrective RAG:** [Yan et al., 2024](https://arxiv.org/pdf/2401.15884).
- **Adaptive RAG:** Jeong et al., 2024, as described in [a later routing study](https://arxiv.org/pdf/2604.03455).
- **Agentic RAG:** surveyed by [Singh et al., 2025](https://arxiv.org/abs/2501.09136).

These papers were read as abstracts or search excerpts, not in full.

---

Previous: [How RAG works](how-rag-works.md) | Next: [Vector database choice](vector-databases.md)
