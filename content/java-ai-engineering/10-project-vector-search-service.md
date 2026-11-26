---
section: "10"
title: "Project 3.1 — A retrieval service, not a table"
kicker: "Track 3 · Vector search"
abstract: "Forget the assistant for a moment. Build the search service underneath it: schema, index choice, distance operator, top-k API and a latency budget. Everything above this layer inherits its mistakes."
time: "26 min"
order: 10
outcomes:
  - "Choose between HNSW and IVFFlat with numbers, not vibes"
  - "Write a pgvector schema that survives an embedding change"
  - "Expose a top-k search API with a latency budget"
  - "Diagnose the three ways a vector index silently degrades"
---

## 10.1 Brief

Four teams want to search four corpora. Rather than four copies of "call the embedding API and query Postgres", build one service: `POST /v1/search` with a corpus, a query, a filter and a `topK`, returning scored chunks in under 120 ms at p95 for a 500k-row corpus.

The assistant from track 1 becomes a client of this service. So does the catalogue from track 2.

## 10.2 Acceptance criteria

1. `POST /v1/search` accepts `{corpus, query, topK ≤ 100, filters, minScore}` and returns `{chunkId, score, text, metadata}`.
2. p95 ≤ 120 ms for a 500k-row corpus with `topK=20`, measured, not assumed.
3. The index is HNSW with tuned `m` and `ef_construction`; `hnsw.ef_search` is set per query from a config value.
4. Every row carries `embedding_model` and `embedding_version`; a query filters on the active version.
5. Filters (tenant, document type, date range) are pushed into SQL, not applied after the search.
6. A `/v1/search/explain` endpoint returns the plan and the parameters used, for debugging recall.
7. Recall against an exact scan is measured on a sample and reported; below 0.95 is a release blocker.

## 10.3 The schema that survives change

```sql
CREATE TABLE embeddings (
  id                bigserial PRIMARY KEY,
  corpus            text        NOT NULL,
  tenant_id         uuid        NOT NULL,
  doc_id            text        NOT NULL,
  chunk_index       int         NOT NULL,
  content           text        NOT NULL,
  metadata          jsonb       NOT NULL DEFAULT '{}',
  embedding_model   text        NOT NULL,
  embedding_version int         NOT NULL,
  embedding         vector(1536) NOT NULL,
  updated_at        timestamptz NOT NULL DEFAULT now(),
  UNIQUE (corpus, tenant_id, doc_id, chunk_index, embedding_version)
);

CREATE INDEX embeddings_lookup ON embeddings (corpus, tenant_id, embedding_version);
CREATE INDEX embeddings_meta   ON embeddings USING gin (metadata jsonb_path_ops);
```

Three columns carry the whole design:

- `embedding_model` — you will change it. Record which one produced this vector, or the next person has to guess from the dimension.
- `embedding_version` — an integer that lets v1 and v2 coexist while v2 backfills. Section 12 runs the migration with it.
- `corpus` — one physical table, many logical corpora. Cheaper to operate than four tables, and the index prefix keeps queries selective.

## 10.4 HNSW or IVFFlat

| | HNSW | IVFFlat |
| --- | --- | --- |
| Build time | Slow, grows with rows | Fast |
| Query time | Fast, ~log | Fast at the right `lists` |
| Needs training data | No | Yes — `lists` from a sample |
| Accuracy as data grows | Stable | Degrades until rebuilt |
| Memory | High (graph in RAM) | Lower |
| Inserts after build | Good | Degrades, needs rebuild |
| Right choice when | Continuous ingestion, 50k–10M rows | Bulk-loaded, mostly read-only, memory-constrained |

```sql
-- HNSW, cosine distance for normalised text embeddings
CREATE INDEX embeddings_vec_hnsw ON embeddings
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

-- per-query, trade recall for latency
SET LOCAL hnsw.ef_search = 100;
```

:::key[Two parameters, two different jobs]
`m` and `ef_construction` are build-time and change the graph's quality. `hnsw.ef_search` is query-time and changes how much of the graph you explore. Tune build parameters once per corpus; tune `ef_search` per endpoint, because an interactive search and a batch re-ranker want different trade-offs from the same index.
:::

:::warn[Common error 10.4.a — the wrong distance operator]
`vector_cosine_ops` with the `<=>` operator, `vector_l2_ops` with `<->`, `vector_ip_ops` with `<#>`. If the index operator class does not match the operator in the query, Postgres silently falls back to a sequential scan: correct results, terrible latency, and no error. Check the plan on day one.
:::

## 10.5 The query

```java
@Repository
class SearchRepository {

    private final JdbcTemplate jdbc;

    List<Hit> search(SearchQuery q, float[] vector) {
        String sql = """
                SELECT id, doc_id, content, metadata,
                       1 - (embedding <=> ?::vector) AS score
                FROM embeddings
                WHERE corpus = ?
                  AND tenant_id = ?
                  AND embedding_version = ?
                  AND (?::jsonb IS NULL OR metadata @> ?::jsonb)
                ORDER BY embedding <=> ?::vector
                LIMIT ?
                """;

        return jdbc.query(sql,
                (rs, i) -> new Hit(rs.getLong("id"), rs.getString("doc_id"),
                        rs.getString("content"), rs.getString("metadata"),
                        rs.getDouble("score")),
                toPgVector(vector), q.corpus(), q.tenantId(), q.version(),
                q.filtersJson(), q.filtersJson(),
                toPgVector(vector), q.topK());
    }
}
```

Note the shape: `ORDER BY` uses the operator so the index is used; the filter lives in `WHERE` so rows are excluded *before* the top-k; the score is computed as `1 - distance` so callers get a similarity they can threshold.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ... ORDER BY embedding <=> '[...]'::vector LIMIT 20;
-- expect: Index Scan using embeddings_vec_hnsw
-- not:   Seq Scan + Sort
```

:::note[Note 10.5.a — filters can defeat the index]
pgvector applies filters after the index scan unless the planner can use a partial index. A very selective filter (`tenant_id` with 200 rows in a 500k table) can make the planner choose a sequential scan, which is fine, or an index scan that discards almost everything, which is not. Measure with real filter selectivity; if one tenant dominates, add a partial index per large tenant.
:::

## 10.6 Measuring recall against the truth

An approximate index is only useful if you know how approximate. Compare against an exact scan on a sample.

```java
@Test
void recall_against_exact_scan_is_above_95_percent() {
    var sample = Fixtures.randomQueries(200);   // real questions, not random vectors
    int hits = 0, total = 0;

    for (var q : sample) {
        var exact = repo.exactSearch(q, 10);       // SET LOCAL enable_indexscan = off
        var approx = repo.search(q.withTopK(10), embed(q));
        var exactIds = exact.stream().map(Hit::id).collect(Collectors.toSet());
        hits += (int) approx.stream().filter(h -> exactIds.contains(h.id())).count();
        total += 10;
    }

    double recall = hits / (double) total;
    assertThat(recall).as("HNSW recall@10 vs exact").isGreaterThanOrEqualTo(0.95);
}
```

Run it when you change `m`, `ef_construction`, `ef_search`, or the embedding model. It is the only test that tells you the index is still doing its job.

## 10.7 The three silent degradations

| Symptom | Cause | Detection | Fix |
| --- | --- | --- | --- |
| Latency creeps up over weeks | Dead tuples, index bloat | `pg_stat_user_indexes`, table bloat query | `VACUUM ANALYZE`, consider `REINDEX CONCURRENTLY` |
| Results feel worse, no errors | Wrong operator class → seq scan, or stale `embedding_version` | `EXPLAIN`, version distribution query | Fix the operator, set the active version |
| Recall drops after a bulk load | HNSW built before the load, or `ef_search` too low | Recall test on the sample | Rebuild index, raise `ef_search` |

```sql
-- the version distribution query you will need
SELECT embedding_version, embedding_model, count(*)
FROM embeddings WHERE corpus = 'docs' GROUP BY 1, 2 ORDER BY 1;
```

## 10.8 What you get back

A search request, its response with scores, and the plan that proves the index was used.

```http
POST /v1/search HTTP/1.1
Content-Type: application/json

{"corpus": "docs", "query": "ERR_4417 export fails", "topK": 3, "minScore": 0.5}
```

```json
{
  "hits": [
    {"chunkId": 88213, "docId": "runbook-export-scheduler", "score": 0.812,
     "text": "ERR_4417 is raised when the export worker cannot acquire the S3 lock…",
     "metadata": {"title": "Export scheduler runbook", "section": "failures"}},
    {"chunkId": 88214, "docId": "runbook-export-scheduler", "score": 0.774,
     "text": "If the lock is held by a stale worker, delete the lock row and retry…",
     "metadata": {"title": "Export scheduler runbook", "section": "recovery"}},
    {"chunkId": 90110, "docId": "errors/reference", "score": 0.531,
     "text": "ERR_4417 — export lock contention. See runbook.", "metadata": {"title": "Error reference"}}
  ],
  "took": {"embedMs": 18, "searchMs": 41, "totalMs": 59},
  "index": {"name": "embeddings_vec_hnsw", "efSearch": 100, "version": 2}
}
```

The plan for that query, which is the check most people skip until latency is a problem:

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT ... ORDER BY embedding <=> '[...]'::vector LIMIT 3;
```

```output
Limit  (cost=48.21..52.09 rows=3 width=612) (actual time=38.9..39.1 rows=3 loops=1)
  ->  Index Scan using embeddings_vec_hnsw on embeddings
        (cost=48.21..1893.40 rows=500000 width=612) (actual time=38.8..39.0 rows=3 loops=1)
        Filter: ((corpus = 'docs') AND (tenant_id = '...') AND (embedding_version = 2))
        Buffers: shared hit=214
Planning Time: 0.312 ms
Execution Time: 39.104 ms
```

`Index Scan`, not `Seq Scan`. If that line reads `Seq Scan` the results are still correct and the p95 is twenty times worse, which is exactly the kind of bug that survives a code review.

The recall test output when someone raises `ef_search` — better recall, more time, and now you have the trade-off in writing:

```output
ef_search=40   recall@10=0.913  p95=41ms
ef_search=100  recall@10=0.972  p95=59ms
ef_search=200  recall@10=0.988  p95=88ms
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `SearchController` | `SearchQuery` | `SearchResponse` | 3 hits |
| `EmbeddingModel` | 22-char query | `float[1536]` | 18 ms |
| `SearchRepository` | vector, filters, `topK` | `List<Hit>` | 41 ms |
| `Hit` | row | id, docId, text, score | `0.812` |
| `RecallTest` | 200 queries | ratio | `0.972` |

:::tip[Put `efSearch` in the response]
Returning `index.efSearch` and `index.version` in every response costs nothing and ends a whole class of argument. When a caller reports worse results, the response body says whether they hit a different index or a lower recall setting.
:::



## 10.9 Definition of done

- [ ] Schema with `embedding_model` and `embedding_version`, unique key including the version.
- [ ] HNSW index with documented `m`, `ef_construction`, and a per-endpoint `ef_search`.
- [ ] Filters in SQL; a test with a selective filter asserts the plan.
- [ ] Recall test against exact scan, ≥ 0.95, run on index or model change.
- [ ] p95 latency measured under load, recorded in the ADR.
- [ ] `/explain` endpoint for debugging.
- [ ] Vacuum and reindex in the ops runbook with a cadence.

:::exercise[Exercise 10.1 · Score the retrieval service]{id="scorecard" labels="Index type justified with numbers,Operator class matches query,Versioned embeddings,Filters pushed into SQL,Recall measured against exact scan,Latency budget measured,Vacuum and reindex runbook" scale="4"}
:::

Next: dense vectors alone lose to a keyword index on half your queries. Fix that with fusion and a reranker — and measure whether the reranker earns its latency.
