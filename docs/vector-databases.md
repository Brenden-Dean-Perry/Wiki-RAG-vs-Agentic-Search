[Home](../README.md)

# Vector database choice: pgvector, Pinecone or Redis

If you already run Postgres, start with pgvector. It keeps vectors next to the data they describe, which removes a system to sync, secure and pay for. Pinecone and Redis remain widely used, and each still fits some workloads better.

![A separate vector store needs a sync job from the main database. With pgvector, Postgres holds the documents and their vectors.](../images/pgvector-vs-separate-store.png)

## Why teams choose pgvector

- **No sync job.** A document and its vector change in the same transaction, so they can’t drift apart.
- **Real filters and joins.** “Current HR policies this user may see” is an ordinary SQL condition.
- **One set of controls.** Backups, access rules, audit and monitoring already cover it.
- **Hybrid search in one place.** Postgres has built-in full-text search to combine with vectors. Its ranking isn’t BM25, which needs another extension.
- **Lower cost at moderate size.** Vectors often fit on a server you already pay for.
- **Less lock-in.** pgvector is open source and offered by most managed Postgres services.

This illustrative query finds the closest passages among current HR documents:

```sql
SELECT d.title, c.body
FROM chunks c
JOIN documents d ON d.id = c.document_id
WHERE d.department = 'HR' AND d.status = 'current'
ORDER BY c.embedding <=> $1   -- distance to the question's embedding
LIMIT 10;
```

## Have companies stopped favoring Pinecone and Redis?

Some have moved, but the evidence doesn’t show a general exit.

| Evidence | What it suggests |
| --- | --- |
| [Confident AI](https://www.confident-ai.com/blog/why-we-replaced-pinecone-with-pgvector) replaced Pinecone with pgvector in 2023, citing the difficulty of integrating it with existing data storage | Supports the shift |
| [Stack Overflow’s 2025 survey](https://survey.stackoverflow.co/2025/ai) of developers working with AI agents: pgvector 17.9%, Pinecone 11.2% | pgvector is ahead of Pinecone in this group |
| The same survey puts Redis first at 42.9% | Redis isn’t out of favor, though the question covered all agent memory and data, not only vectors |
| [Pinecone](https://www.pinecone.io/pinecone-answers/) says it has more than 10,000 customers | Pinecone is still in wide use, by its own count |
| [Notion](https://www.notion.com/blog/two-years-of-vector-search-at-notion), once named by Pinecone as a customer, cut search engine spend by 60% by moving to turbopuffer | Cost drives moves, but not always to Postgres |

Some articles say Notion moved to Postgres. Notion’s own account names turbopuffer, a different specialized search database.

## Side by side

|  | pgvector | Pinecone | Redis |
| --- | --- | --- | --- |
| What it is | Postgres extension | Managed vector database | In-memory data store with vector search |
| Best fit | Apps already on Postgres | Large or spiky search with no servers to run | Very low latency, caching, short-term agent memory |
| Main drawback | You tune and scale it | A second system, billed by usage | Vectors held in memory get expensive |
| Joins with business data | Yes, in SQL | No, metadata filters only | No, attribute filters only |
| Pricing | Free extension, you pay for the server | Free tier, $20 flat, or usage from a $50 monthly minimum | Open source or paid cloud service |
| License | Open source | Proprietary | AGPL option since Redis 8 (2025) |

**Why Pinecone bills can climb.** A query uses one read unit per GB of the namespace it searches, from $16 per million units. Searching 10 GB one million times a month is 10 million units, or about $160. Splitting data into small namespaces keeps that down.

**Why Redis bills can climb.** Redis itself says that [millions of 768-dimension vectors can take hundreds of gigabytes of RAM](https://redis.io/blog/tech-dive-comprehensive-compression-leveraging-quantization-and-dimensionality-reduction/). Its newer compression options reduce that. Licensing also unsettled some users: the 2024 license change led to the Valkey fork, before Redis [added the AGPL in 2025](https://www.infoq.com/news/2025/05/redis-agpl-license).

## Limits of pgvector

- **Memory.** The faster index type, HNSW, slows sharply when it no longer fits in RAM. ClickHouse, which sells a competing database, [estimates 20 to 25 KB per 1,536-dimension vector](https://clickhouse.com/resources/engineering/scale-vector-search-postgres), or 20 to 25 GB per million.
- **Filtered searches can come back short.** Filters run after the index scan. At default settings, a filter matching 10% of rows leaves about 4 results. Version 0.8.0 added [iterative scans](https://github.com/pgvector/pgvector) to fix this, but you must turn them on.
- **Vector size.** Indexes cover up to 2,000 dimensions, or 4,000 at half precision.
- **Shared load.** Heavy vector search and index builds compete with your application’s own queries. A read replica helps with search.

## When a specialized store is worth it

1. You have hundreds of millions to billions of vectors.
2. You need very low response times under heavy load. ClickHouse suggests under 20 ms for the slowest 1% of queries as a signal.
3. You re-embed the whole collection often.
4. Nobody on the team can run or tune Postgres.

Published thresholds for leaving pgvector range from a few million to 50 million vectors, and many come from vendors. Test with your own data, filters and traffic.

Before choosing any of these, check that you need embeddings at all. Keyword search beat embeddings in the large-scale test on the [Evidence page](evidence.md).

---

Previous: [Types of RAG](types-of-rag.md) | Next: [How agentic search works](how-agentic-search-works.md)
