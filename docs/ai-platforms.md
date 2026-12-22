[Home](../README.md)

# What AI platforms use

Anthropic, OpenAI and Palantir each use both approaches. Their coding agents search live files, their document features use an index, and Palantir adds agents that query structured business data.

![Claude, ChatGPT, OpenAI and Palantir products placed in four groups: load everything, search an index, agent on records, agent on live files.](../images/platform-comparison.png)

This page relies on public documentation, which describes behavior more fully than internals. Vendors change these systems often.

## Anthropic: Claude

**Claude Code searches live files.** Its creator, Boris Cherny, has said early versions used RAG with a local vector database, and that agentic search generally worked better. He has [described it as glob and grep](https://yage.ai/share/why-coding-agents-still-use-grep-en-20260327.md).

The tools behind it depend on the system, according to the [Claude Code tools reference](https://code.claude.com/docs/en/tools-reference):

- The dedicated Grep tool is built on ripgrep and skips files listed in `.gitignore`.
- On macOS, Linux and WSL, Grep and Glob are left out of the default tools. Claude runs `grep` and `find` in the shell, which call embedded versions of `ugrep` and `bfs`.
- An optional language-server tool adds jump-to-definition and find-references.

So “Claude Code uses ripgrep” is only partly true today. Anthropic calls the overall design a hybrid, because `CLAUDE.md` files load up front and everything else is [found as needed](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

**Claude Projects uses RAG when it has to.** Project files go straight into the prompt while they fit. Near the context limit, paid plans [switch to RAG automatically](https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects), which raises capacity up to 10 times.

## OpenAI: ChatGPT, the API and Codex

**ChatGPT combines both steps for uploaded files.** OpenAI’s [ChatGPT Enterprise guide](https://help.openai.com/en/articles/10029836-optimizing-file-uploads-in-chatgpt-enterprise) says up to about 110,000 tokens of text go into the prompt. The rest goes to a private index searched by keyword and by meaning. Spreadsheets are handled by running Python instead.

The same guide shows the shift toward agentic behavior: GPT-series models search once per prompt, while o-series reasoning models can run two or three searches, each informed by the last.

**The API offers managed RAG.** OpenAI’s [vector stores](https://developers.openai.com/api/docs/guides/retrieval) split files into 800-token chunks with 400 tokens of overlap by default. They support filters, query rewriting and reranking.

**Codex CLI searches live files.** Its instructions tell the model to [prefer `rg` over grep](https://yage.ai/share/why-coding-agents-still-use-grep-en-20260327.md) because it’s faster.

## Palantir: AIP

Palantir’s approach centers on the **ontology**, a model of a business as linked objects such as plants, orders and suppliers. An agent can follow the link from an order to its supplier instead of hoping two passages mention both.

- **RAG on the ontology.** Palantir’s [ontology-augmented generation guide](https://www.palantir.com/docs/foundry/ontology/ontology-augmented-generation/) stores document chunks and their embeddings as ontology objects. It covers keyword search, hybrid search and rank fusion, and advises skipping search when the content fits in the prompt.
- **Chatbots query objects.** The [object query tool](https://www.palantir.com/docs/foundry/chatbot-studio/tools/) lets the model filter, aggregate and follow links. The older semantic search tool is marked legacy, and Palantir recommends its “Ontology context” retrieval feature instead.
- **AIP Analyst is agentic search over business data.** Its [tools](https://www.palantir.com/docs/foundry/aip-analyst/capabilities) include object search, SQL, aggregation and semantic search inside PDFs.

## At a glance

| Product | Main method | Prebuilt index? |
| --- | --- | --- |
| Claude Code | Agentic search of live files | No |
| Claude Projects | Full files, then RAG near the limit | Only for large projects |
| ChatGPT file uploads | Full text up to a limit, plus hybrid search | Yes |
| OpenAI vector stores | RAG | Yes |
| Codex CLI | Agentic search with ripgrep | No |
| Palantir AIP chatbots | Object queries plus optional retrieval | Ontology |
| Palantir AIP Analyst | Agentic search over the ontology and datasets | Ontology |

**A counterexample worth knowing: Cursor.** Cursor reported that adding semantic search to grep [raised answer accuracy by 12.5% on average](https://cursor.com/blog/semsearch), with the clearest gains in large codebases. Whether it still works that way is unclear. As of December 2026, Cursor’s search documentation redirects to a [Grok Build page](https://docs.grok.com/build/agents-window/agent/tools/search.md) that describes a local regex index and says it stores no embeddings of your code.

---

Previous: [grep and ripgrep](grep-and-ripgrep.md) | Next: [Evidence](evidence.md)
