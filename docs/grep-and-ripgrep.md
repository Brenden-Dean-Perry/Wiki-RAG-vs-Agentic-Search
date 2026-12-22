[Home](../README.md)

# grep and ripgrep for agentic search

`grep` prints every line that matches a pattern. ripgrep (`rg`) does the same job with defaults that suit an agent: it searches folders recursively, runs in parallel, and skips files listed in `.gitignore`, hidden files and binaries.

## Why agents use them

- **Exact.** A match is a match, so the agent can trust the result and cite the file and line.
- **Current.** They read the files on disk, including edits made seconds ago.
- **Cheap to start.** There’s no index, embedding model or database.
- **Easy to check.** Anyone can rerun the command.

|  | grep | ripgrep |
| --- | --- | --- |
| Availability | On nearly every Unix system | Usually installed separately |
| Search a whole folder | Needs `-r` | Default |
| Skips ignored, hidden and binary files | No | Yes |
| Speed on a large repository | Slower | Faster, uses several cores |
| Limit by file type | `--include='*.py'` | `-t py` or `-g '*.py'` |

## A worked example

Question: “What happens when a payment fails, and how many times do we retry?” The outputs below come from ripgrep 14.1.0 on a small sample project.

**Step 1. Find which files mention it.** File names only, so the result stays short.

```bash
$ rg -l PaymentFailedError .
./src/api/errors.py
./src/billing/retry.py
```

**Step 2. See the lines.** The error is raised in one file and handled in the other.

```bash
$ rg -n PaymentFailedError .
./src/api/errors.py:1:from billing.retry import PaymentFailedError
./src/api/errors.py:4:    if isinstance(err, PaymentFailedError):
./src/billing/retry.py:9:    raise PaymentFailedError(invoice.id)
```

**Step 3. Follow the trail.** Opening `retry.py` shows a name worth searching: `MAX_ATTEMPTS`.

```bash
$ rg -n -C1 MAX_ATTEMPTS src
src/billing/retry.py:1:MAX_ATTEMPTS = 4
src/billing/retry.py-2-
src/billing/retry.py-3-def charge_with_retry(invoice):
src/billing/retry.py:4:    for attempt in range(MAX_ATTEMPTS):
src/billing/retry.py-5-        try:
```

**Answer:** the charge is tried up to 4 times, then the code raises `PaymentFailedError`, which the API returns as status 402.

**The blind spot.** Billing teams call this process “dunning”, and `rg dunning .` returns nothing because that word isn’t in the project. An agent recovers by trying “retry”, “declined” or “failed”. Embeddings may find it on the first try.

## Command cheat sheet

| Goal | Command |
| --- | --- |
| List files the agent could search | `rg --files .` |
| Files that contain a match | `rg -l 'pattern' .` |
| Matches with line numbers | `rg -n 'pattern' .` |
| Three lines of context | `rg -n -C3 'pattern' .` |
| Only Python files | `rg -t py 'pattern' .` |
| Whole word, any case | `rg -w -i 'token' .` |
| Literal text, no regex | `rg -F 'price[0]' .` |
| Several words at once | `rg -i 'retry\|declined\|failed' .` |
| Count per file | `rg -c 'pattern' .` |
| At most 5 matches per file | `rg -m 5 'pattern' .` |
| Include ignored and hidden files | `rg -uu 'pattern' .` |
| Match across lines | `rg -U 'start[\s\S]*?end' .` |

## Pitfalls when an agent runs it

- **Always give a path, even `.`** With no path and piped input, `rg` waits for that input. This stalled a scripted run while the example above was being prepared.
- **“No match” exits with code 1.** A wrapper that treats every non-zero code as a failure will report an error that didn’t happen. Real errors exit with 2.
- **Missing results may be ignored files.** Check with `-uu` before deciding something doesn’t exist.
- **Broad patterns flood the context.** Searching for `id` or `data` can return thousands of lines, so start with `-l` or `-c`.
- **PDF and Word files need converting to text first.** ripgrep reads plain text.

## When grep stops being enough

ripgrep rereads the files on every search, so very large repositories slow it down. Cursor’s team [reportedly saw single searches take over 15 seconds](https://yage.ai/share/why-coding-agents-still-use-grep-en-20260327.md) in big codebases and built a local index for regex search in response.

The next steps up, in order of effort, are a language server for definitions and references, an index for text or regex search, and then embeddings.

---

Previous: [How agentic search works](how-agentic-search-works.md) | Next: [What AI platforms use](ai-platforms.md)
