# RAG vs agentic search

Use RAG when many people ask questions of a large, fairly stable document set. Use agentic search when an agent works through live files, especially code. For hard questions over a large collection, combine them: let the agent call a ranked search tool.

Last updated: December 22, 2026

## Contents

- [How RAG works](docs/how-rag-works.md): the pipeline, keyword and meaning search, and fixes for weak results
- [Types of RAG](docs/types-of-rag.md): ten common variants, and terms that get mixed up
- [Vector database choice](docs/vector-databases.md): pgvector, Pinecone and Redis compared
- [How agentic search works](docs/how-agentic-search-works.md): the search loop and what it costs
- [grep and ripgrep](docs/grep-and-ripgrep.md): a worked example, command cheat sheet and pitfalls
- [What AI platforms use](docs/ai-platforms.md): Claude, ChatGPT, Codex and Palantir
- [Evidence](docs/evidence.md): test results, and how to test your own case
- [Glossary](docs/glossary.md): short definitions
- [References](docs/references.md): every source cited in this wiki

## The short answer

**RAG (retrieval-augmented generation)** prepares an index in advance. Each question pulls the closest passages from it and adds them to the prompt.

**Agentic search** gives the model search tools and lets it decide what to look for, read the result, and search again.

![Two flows. RAG: question, search the index, add top passages, model answers. Agentic search: question, model searches, reads the result, and repeats until it can answer.](images/rag-vs-agentic-search.png)

The terms overlap. In the broad sense, agentic search is a form of RAG, because it also retrieves text to support an answer. In the comparisons below, “RAG” means the classic pipeline: index first, retrieve once, then answer. [Types of RAG](docs/types-of-rag.md) covers the other variants and where the lines fall.

## Side by side

|  | RAG | Agentic search |
| --- | --- | --- |
| Who decides what to retrieve | A fixed pipeline | The model, step by step |
| Setup | Split, embed, index and keep in sync | Search tools and access to the files |
| Freshness | As current as the last index run | Reads the source as it is now |
| Strongest at | Finding meaning when the wording differs | Exact names, following a trail across files |
| Weakest at | Questions that need several linked lookups | Vague wording, very large collections |
| Speed | One lookup, predictable | Several model calls, varies by question |
| Tokens per question | Low and steady | High, grows with the collection |
| Access control | Must be rebuilt inside the index | Can use the source system’s own permissions |
| When it goes wrong | Hard to see why a passage ranked low | The search commands are there to read |

## Pros and cons

**RAG**

- **Pro:** scales to very large collections at a low cost per question.
- **Pro:** matches “time off” to a policy titled “annual leave”.
- **Con:** chunks can lose their context, so a passage says “revenue grew 3%” without saying whose.
- **Con:** the index is a second copy of your data to refresh, secure and pay for.

**Agentic search**

- **Pro:** nothing to build first, and no stale index.
- **Pro:** recovers from a bad first search by trying another.
- **Con:** slower and heavier on tokens, because each step is another model call.
- **Con:** can run down dead ends, or miss a file that uses a word it never tried.

## How to choose

![Decision tree. If everything fits in the prompt, include it all. If it is code, logs or files, use agentic search with ripgrep. If it is records, let the agent query the system. If questions need linked lookups, use an agent plus ranked search. Otherwise use hybrid RAG.](images/how-to-choose.png)

On the first question, Anthropic’s guide is about 200,000 tokens, roughly 500 pages. Below that, it suggests [putting the whole knowledge base in the prompt](https://www.anthropic.com/engineering/contextual-retrieval).

| Situation | Start with | Why |
| --- | --- | --- |
| Coding assistant in one repository | Agentic search | Code has exact names and changes constantly |
| HR or policy help bot | RAG | Stable documents, and people phrase things their own way |
| Incident investigation in logs | Agentic search | Each clue decides the next search |
| Customer support at high volume | RAG | Cost and speed per question matter most |
| Due diligence across thousands of files | Both | Ranked search narrows the pile, then the agent reads closely |
| Orders, assets, inventory | Agent querying the database or ontology | Counts and filters need exact results, not similar text |
