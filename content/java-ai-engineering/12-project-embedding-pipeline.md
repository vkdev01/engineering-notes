---
section: "12"
title: "Project 3.3 — Re-embedding 4 million chunks without downtime"
kicker: "Track 3 · Vector search"
abstract: "The embedding model you chose is now 40% cheaper and 6 points better on your eval. Changing it means recomputing every vector in the corpus — while the assistant keeps answering. This is that migration."
time: "30 min"
order: 12
outcomes:
  - "Design a versioned re-embedding migration with a cutover"
  - "Batch, rate-limit and resume an embedding backfill"
  - "Isolate tenants at the database level, not the query level"
  - "Roll back a bad embedding model in one statement"
---

## 12.1 Brief

4.2 million chunks, embedded with model A at 1,536 dimensions. Model B is better on your eval and cheaper. Dimensions differ, so you cannot mix vectors in one column. The assistant serves 40 requests a minute and may not go down, and you need to be able to abort halfway and roll back.

This is a classic expand-migrate-contract, applied to vectors.

## 12.2 Acceptance criteria

1. Both models' vectors coexist during the migration; no query mixes versions.
2. The backfill is idempotent, resumable, and rate-limited to a configured embeddings-per-second budget.
3. Cutover is a single configuration change: flip `active-version`.
4. Rollback is the same change in reverse, and takes effect within one deploy — or immediately, via a config service.
5. Cost of the backfill is estimated before it starts and reconciled after it finishes.
6. A tenant can be re-embedded independently, for the case where one tenant's corpus changes shape.
7. Row-level security enforces tenant isolation at the database, not only in application SQL.

## 12.3 The migration

```mermaid
flowchart LR
    A["v1 active<br/>model A · 1536d"] --> B["Add column<br/>embedding_v2 vector(1024)"]
    B --> C["Backfill job<br/>batched, resumable"]
    C --> D["Index v2<br/>HNSW CONCURRENTLY"]
    D --> E["Shadow read<br/>compare nDCG"]
    E --> F{"Better?"}
    F -->|"yes"| G["Flip active-version = 2"]
    F -->|"no"| H["Drop v2, keep v1"]
    G --> I["Observe 7 days"]
    I --> J["Drop v1 column + index"]
```

```sql
ALTER TABLE embeddings ADD COLUMN embedding_v2 vector(1024);
ALTER TABLE embeddings ADD COLUMN v2_embedded_at timestamptz;

-- concurrent: does not lock writes
CREATE INDEX CONCURRENTLY embeddings_vec_v2_hnsw
  ON embeddings USING hnsw (embedding_v2 vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);
```

:::key[Why a new column and not a new table]
A new column keeps every row's metadata, permissions and foreign keys in place, and makes the backfill a single `UPDATE`. A new table doubles the row count you have to reconcile and gives you two sources of truth during the window when both are live. Column-level expand/contract is the cheaper migration.
:::

## 12.4 The backfill

```java
@Component
class ReembedJob {

    private final JdbcTemplate jdbc;
    private final EmbeddingModel modelB;
    private final RateLimiter limiter;             // permits per second, e.g. 200
    private final BackfillProperties props;

    @Scheduled(fixedDelay = 1_000)
    void step() {
        if (!props.enabled()) return;

        var batch = jdbc.query("""
                SELECT id, content FROM embeddings
                WHERE embedding_v2 IS NULL
                  AND (?::uuid IS NULL OR tenant_id = ?::uuid)
                ORDER BY id
                LIMIT ?
                """, rowMapper(), props.tenantId(), props.tenantId(), props.batchSize());

        if (batch.isEmpty()) { log.info("backfill complete"); return; }

        var texts = batch.stream().map(Row::content).toList();
        limiter.acquire(texts.size());
        var vectors = modelB.embedAll(texts).content();

        jdbc.batchUpdate("""
                UPDATE embeddings SET embedding_v2 = ?::vector, v2_embedded_at = now()
                WHERE id = ?
                """, batch.stream()
                        .map(r -> new Object[]{ toPgVector(vectors.get(batch.indexOf(r))), r.id() })
                        .toList());
    }
}
```

Four properties of this job matter more than the code:

- **Idempotent by predicate.** `WHERE embedding_v2 IS NULL` means a crash mid-batch costs at most one batch of work on restart. No checkpoint file, no offset to corrupt.
- **Bounded batch size.** 256 chunks per call keeps memory flat and makes progress observable.
- **Rate-limited.** The limiter is the provider's rate limit expressed in code; without it you get 429s that look like failures.
- **Resumable by tenant.** The same job with a tenant filter re-embeds one tenant, which is what you need when one corpus turns out to be full of scanned PDFs.

## 12.5 Cutover and rollback

```java
record RetrievalProperties(int activeVersion, int shadowVersion) {}
```

```java
List<Hit> search(SearchQuery q, float[] vector) {
    int version = props.activeVersion();
    String column = version == 2 ? "embedding_v2" : "embedding";
    // one branch, one column, no mixing
}
```

The cutover is a config flip; the deploy is not required if the property is refreshed from a config service. Rollback is the same flip. Both are safe because no query ever compares a v1 vector with a v2 vector — which would return nonsense, not an error, and that is the failure mode to design out.

:::warn[Common error 12.5.a — comparing across models]
Cosine similarity between a model-A vector and a model-B vector is a number in `[-1,1]` and completely meaningless. There is no error, no exception, no warning: results just get worse in a way that looks like a retrieval tuning problem. Enforce it in the query with a `WHERE embedding_version = ?` predicate, and add a test that inserts two versions and asserts only one is returned.
:::

## 12.6 Tenant isolation at the database

Application-level `WHERE tenant_id = ?` is one forgotten clause away from a breach. Postgres row-level security makes the database refuse.

```sql
ALTER TABLE embeddings ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation ON embeddings
  USING (tenant_id = current_setting('app.tenant_id')::uuid);

-- the application sets it per transaction
-- SET LOCAL app.tenant_id = '...';
```

```java
@Component
class TenantContext {

    private final JdbcTemplate jdbc;

    <T> T inTenant(UUID tenantId, Supplier<T> work) {
        return transactionTemplate.execute(status -> {
            jdbc.execute("SET LOCAL app.tenant_id = '%s'".formatted(tenantId));
            return work.get();
        });
    }
}
```

Now a query that forgets the tenant returns zero rows instead of another customer's runbook. It also makes the retrieval tests honest: a cross-tenant test fails loudly rather than returning data.

## 12.7 Cost of the backfill

| Line | Value |
| --- | --- |
| Chunks to embed | 4,200,000 |
| Average tokens per chunk | 420 |
| Total tokens | 1.76 billion |
| Price per million tokens (model B) | ₹X |
| Estimated cost | 1,764 × ₹X |
| Rate limit | 200 chunks/s |
| Wall-clock at full rate | ~5.8 hours |
| Realistic wall-clock at 60% | ~10 hours |

Do this arithmetic *before* you start, and reconcile after: the difference between estimate and actual is your chunk-size assumption being wrong, and it is worth knowing by how much.

## 12.8 What you get back

The job's log, the version distribution at three moments in the migration, and the config flip.

```output
02:00:01 INFO  ReembedJob starting: model=text-embedding-3-large dim=1024 batch=256 tenant=*
02:00:04 INFO  batch 1/16406  embedded=256   rate=213/s  eta=09h12m
02:41:19 INFO  batch 984/16406 embedded=251904 rate=198/s eta=09h38m
04:12:07 WARN  provider 429, backing off 2s (attempt 1/3)
04:12:09 INFO  resumed at batch 1841
06:58:44 INFO  backfill complete: 4,200,000 rows, 0 nulls, elapsed 4h58m
```

The version distribution — the query you run before and after the cutover, and the one that tells you the backfill actually finished:

```sql
SELECT embedding_version, embedding_model, count(*),
       count(embedding_v2) AS v2_rows
FROM embeddings GROUP BY 1, 2 ORDER BY 1;
```

```output
 version | model                    |  count  | v2_rows
---------+--------------------------+---------+---------
       1 | text-embedding-3-small   | 4,200,000 | 4,200,000
       2 | text-embedding-3-large   | 4,200,000 | 4,200,000
```

Before the backfill the second row does not exist; during it, `v2_rows` climbs from 0 to 4,200,000 and that number is your progress bar. After the old column is dropped, the first row disappears.

The cutover, which is the whole deploy:

```yaml
retrieval:
  active-version: 2        # was 1
  shadow-version: 0
```

The shadow comparison that justified it, run before the flip:

```output
                     nDCG@10   recall@20   p95
v1 (3-small, 1536d)    0.781     0.902      62ms
v2 (3-large, 1024d)    0.834     0.931      68ms
```

And the rollback, identical in cost:

```yaml
retrieval:
  active-version: 1        # one line, one config push, no rebuild
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `ReembedJob` | batch of 256 rows | 256 vectors | 198/s |
| `RateLimiter` | permits needed | blocks or proceeds | 200/s cap |
| `JdbcTemplate` | `UPDATE … WHERE embedding_v2 IS NULL` | rows updated | 4,200,000 |
| `RetrievalProperties` | `active-version` | column choice | `embedding_v2` |
| `TenantContext` | tenant id | `SET LOCAL app.tenant_id` | 1 per transaction |

:::note[Resumability is the row count]
There is no checkpoint file in this design. `WHERE embedding_v2 IS NULL` *is* the checkpoint, and `count(embedding_v2)` *is* the progress bar. The moment you add a separate offset you have two sources of truth that can disagree after a crash.
:::



## 12.9 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Backfill outruns the rate limit | 429s, retries, slow progress | Limiter in code; exponential backoff with jitter |
| Partial cutover | Half the corpus in v2, queries split | Version predicate; cutover only when `count(embedding_v2 IS NULL) = 0` |
| Index build locks writes | Ingest job blocked for minutes | `CREATE INDEX CONCURRENTLY`, off-peak |
| Bad model discovered after cutover | nDCG drops in production | Flip `active-version` back; v1 column is still there |
| Tenant data leaks during shadow read | Cross-tenant hit in comparison | RLS, plus the shadow read uses the same tenant context |

## 12.10 Definition of done

- [ ] Version column and per-version index; no query mixes versions, proven by test.
- [ ] Backfill idempotent by predicate, batched, rate-limited, tenant-filterable.
- [ ] Cutover and rollback are config changes with a documented runbook.
- [ ] RLS enabled with a policy and a cross-tenant test that expects zero rows.
- [ ] Cost estimated before, reconciled after, both in the ADR.
- [ ] Old column dropped only after the observation window, in a separate PR.

:::exercise[Exercise 12.1 · Score the migration]{id="scorecard" labels="Versioned vectors,Idempotent resumable backfill,Rate limit in code,Config-flip cutover,Rollback tested,Row-level security,Cost estimated and reconciled" scale="4"}
:::

Next: track 4. The service has retrieval and tools; MCP is how you expose them to a model you do not control.
