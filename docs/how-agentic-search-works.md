[Home](../README.md)

# How agentic search works

Agentic search works the way a person looks through an unfamiliar folder: check the names, search for a likely word, open the best match, and follow what it mentions.

![The agentic search loop. The model calls search tools, reads the results, and repeats until it has enough evidence to answer.](../images/agentic-search-loop.png)

## What makes it work

- **References instead of contents.** The agent holds file paths and queries, and loads text only when it needs it. Anthropic calls this [“just in time” context](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).
- **Each result improves the next search.** A search for an error name turns up a function, and the function name becomes the next search.
- **Structure is a clue.** Folder names, file names and dates tell the agent where to look first.

## What it costs

Running searches live is slower than fetching from a prepared index, and an unguided agent can fill its context with dead ends. These habits limit both:

1. Start with file names only, then matching lines, then the few lines around them.
2. Cap the output of every search.
3. Give broad exploration to a sub-agent that returns only a summary.
4. Keep a short map of the project in the prompt, such as a `CLAUDE.md` or `AGENTS.md` file.
5. Set a limit on search steps, and have the agent say what it couldn’t find.

## The tools don’t have to be grep

The loop is what makes search agentic, not the tool. The same loop can call a vector index, SQL, a web search or a company API. Pairing the loop with a ranked index often works best on large collections, as the [Evidence page](evidence.md) shows.

---

Previous: [Vector database choice](vector-databases.md) | Next: [grep and ripgrep](grep-and-ripgrep.md)
