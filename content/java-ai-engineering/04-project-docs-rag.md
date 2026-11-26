---
section: "4"
title: "Project 1.2 — Answers with citations"
kicker: "Track 1 · Spring AI"
abstract: "A retrieval-augmented assistant over 8,400 internal pages. Two pipelines, not one: an ingestion job that can be re-run, and a query path that refuses to answer when the context does not support it."
time: "30 min"
order: 4
outcomes:
  - "Build an ingestion pipeline that is idempotent and re-runnable"
  - "Wire pgvector retrieval into a ChatClient with an advisor"
  - "Make the assistant refuse instead of invent"
  - "Measure retrieval recall with a golden set"
---

## 4.1 Brief

Support engineers answer the same 200 questions a week, and the answers are in Confluence, in runbooks, and in three Google Docs nobody can find. Build an assistant that answers from that corpus and cites the page it used.

Two rules decide whether this project succeeds:

- **A wrong answer is worse than no answer.** The assistant must say "I could not find this in the documentation" rather than fill the gap from the model's training data.
- **The corpus changes.** Pages are edited, split, deleted. Ingestion must be re-runnable without duplicating chunks, and re-embedding must not require downtime.

:::key[The insight most tutorials skip]
There are two systems here with different lifecycles. The ingestion pipeline runs on a schedule and can take twenty minutes. The query path runs at 40 requests a minute and must answer in 1.5 s. Sharing code between them is fine; sharing a transaction boundary is not.
:::

## 4.2 Acceptance criteria

1. `POST /api/v1/ask` with `{question, tenantId}` returns an answer plus a non-empty `citations` array of `{docId, title, url, score}`.
2. With no retrieved chunk above `0.55` cosine similarity, the response is `200` with `grounded: false` and a fixed refusal sentence — not a model-generated apology.
3. Ingestion of the same document twice leaves exactly one set of chunks (idempotent by `doc_id` + `content_hash`).
4. Re-indexing one document does not affect any other document.
5. A golden set of 40 questions achieves recall@5 ≥ 0.85, asserted in CI.
6. Every chunk carries `tenant_id`, `doc_id`, `chunk_index`, `source_url`, `content_hash`, `embedded_at`.
7. p95 end-to-end latency ≤ 1.5 s for a 2,000-token context.

## 4.3 Architecture

```mermaid
flowchart TB
    subgraph Ingest["Ingestion (scheduled, 20 min budget)"]
        SRC["Confluence / Git / Drive"] --> RD["DocumentReader"]
        RD --> CH["TokenTextSplitter"]
        CH --> EN["EmbeddingModel"]
        EN --> UP["Upsert by doc_id"]
    end
    subgraph Query["Query path (1.5 s budget)"]
        Q["Question"] --> QE["Embed question"]
        QE --> SR["pgvector search topK=20"]
        SR --> FL{"score >= 0.55?"}
        FL -->|"no"| RF["Refusal, grounded=false"]
        FL -->|"yes"| AS["Prompt assembly + budget"]
        AS --> MD["Chat model"]
        MD --> AN["Answer + citations"]
    end
    UP --> PG[("pgvector: chunks")]
    PG --> SR
```

Note what is missing: no reranker in v1. It costs 80–200 ms and, without an eval harness, you cannot prove it earns that. Add it in section 11 with numbers.

## 4.4 The schema

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE chunks (
  id            bigserial PRIMARY KEY,
  tenant_id     uuid        NOT NULL,
  doc_id        text        NOT NULL,
  chunk_index   int         NOT NULL,
  title         text        NOT NULL,
  source_url    text        NOT NULL,
  content       text        NOT NULL,
  content_hash  char(64)    NOT NULL,          -- sha-256 of content
  embedded_at   timestamptz NOT NULL DEFAULT now(),
  embedding     vector(1536) NOT NULL,
  UNIQUE (tenant_id, doc_id, chunk_index)
);

CREATE INDEX chunks_tenant_doc ON chunks (tenant_id, doc_id);

-- HNSW: build cost is high, query cost is low, no training step.
CREATE INDEX chunks_embedding_hnsw ON chunks
  USING hnsw (embedding vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);
```

:::note[Note 4.4.a — why HNSW here]
HNSW needs no training data and stays accurate as rows arrive, which matters when ingestion is continuous. IVFFlat builds faster and uses less memory but needs a representative sample to pick its lists, and degrades until the table is large enough. At 50k–5M chunks, HNSW with `m=16` is the safe default; section 10 has the tuning table and the recall/latency trade-off.
:::

## 4.5 Ingestion

```java
@Component
class IngestionJob {

    private final DocumentSource source;
    private final TokenTextSplitter splitter;
    private final EmbeddingModel embeddings;
    private final JdbcTemplate jdbc;

    @Scheduled(cron = "0 0 2 * * *")
    void nightly() {
        source.changedSince(lastRun()).forEach(this::index);
    }

    void index(SourceDocument doc) {
        var chunks = splitter.apply(List.of(new Document(doc.text(), doc.metadata())));
        var vectors = embeddings.embed(chunks.stream().map(Document::getText).toList());

        jdbc.execute("DELETE FROM chunks WHERE tenant_id = ? AND doc_id = ?",
                ps -> { ps.setObject(1, doc.tenantId()); ps.setString(2, doc.id()); });

        for (int i = 0; i < chunks.size(); i++) {
            jdbc.update("""
                INSERT INTO chunks (tenant_id, doc_id, chunk_index, title, source_url,
                                    content, content_hash, embedding)
                VALUES (?, ?, ?, ?, ?, ?, ?, ?::vector)
                """,
                doc.tenantId(), doc.id(), i, doc.title(), doc.url(),
                chunks.get(i).getText(), sha256(chunks.get(i).getText()),
                toPgVector(vectors.get(i)));
        }
    }
}
```

```java
@Bean
TokenTextSplitter splitter() {
    return TokenTextSplitter.builder()
            .withChunkSize(500)          // tokens, not characters
            .withMinChunkSizeChars(200)  // drop fragments
            .withKeepSeparator(true)
            .build();
}
```

Three decisions worth defending in review:

- **Delete-then-insert per document, in one transaction.** It is the simplest idempotent write. The alternative — diffing chunk hashes and updating in place — only pays off above roughly 100k documents, and it is much easier to get wrong.
- **500-token chunks with 200-character minimum.** Small enough that a chunk is about one idea, large enough to stand alone. Chunking is the highest-leverage parameter in the whole pipeline; section 11 measures it.
- **`content_hash` stored even though v1 does not diff.** It is the field that makes incremental re-embedding possible later, and it costs 64 bytes per row.

## 4.6 The query path

```java
@Service
class AskService {

    private final ChatClient chatClient;
    private final VectorStore vectorStore;
    private final AskProperties props;

    AskService(ChatModel model, VectorStore vectorStore, AskProperties props) {
        this.chatClient = ChatClient.builder(model)
                .defaultSystem("""
                        You answer questions using only the CONTEXT below.
                        If the context does not contain the answer, say so in one sentence.
                        Never use outside knowledge. Cite sources as [1], [2] in the order given.
                        """)
                .build();
        this.vectorStore = vectorStore;
        this.props = props;
    }

    Answer ask(String question, UUID tenantId) {
        var request = SearchRequest.builder()
                .query(question)
                .topK(20)
                .similarityThreshold(props.minScore())   // 0.55
                .filter("tenant_id == '%s'".formatted(tenantId))
                .build();

        List<Document> hits = vectorStore.similaritySearch(request);
        if (hits == null || hits.isEmpty()) {
            return Answer.refused("I could not find this in the documentation.");
        }

        String context = IntStream.range(0, hits.size())
                .mapToObj(i -> "[%d] %s%n%s".formatted(
                        i + 1, hits.get(i).getMetadata().get("title"), hits.get(i).getText()))
                .collect(Collectors.joining("\n\n"));

        String body = chatClient.prompt()
                .user(u -> u.text("CONTEXT:\n{context}\n\nQUESTION: {question}")
                        .param("context", context)
                        .param("question", question))
                .call()
                .content();

        return Answer.grounded(body, citations(hits));
    }
}
```

:::warn[Common error 4.6.a — the filter is not optional]
`filter("tenant_id == ...")` is the difference between a multi-tenant assistant and a data breach. In Spring AI the filter is translated to a SQL `WHERE`; if you forget it, the vector search is global and the model will happily cite another customer's runbook. Write the test for this in the same commit as the feature.
:::

## 4.7 Refusing properly

The refusal must be produced *before* the model call, not by the model. A model asked to refuse will often refuse in a way that still leaks a guess ("I could not find this, but typically SSO errors mean..."). Structural refusal is a fixed sentence the service returns, with `grounded: false`, so the UI can style it differently and your analytics can count it.

| Situation | Behaviour |
| --- | --- |
| No hit above threshold | Fixed refusal, no model call, ~40 ms |
| Hits exist but model says it cannot answer | Return answer with `grounded: false` if it matches the refusal pattern |
| Model cites a source not in the hit list | Strip the citation, log `citation_mismatch` |
| Question is a prompt injection | Refusal, log, and rate-limit the caller |

```java
private static final Pattern CITATION = Pattern.compile("\\[(\\d+)]");

List<Citation> citations(List<Document> hits) {
    return IntStream.range(0, hits.size())
            .mapToObj(i -> new Citation(
                    (String) hits.get(i).getMetadata().get("doc_id"),
                    (String) hits.get(i).getMetadata().get("title"),
                    (String) hits.get(i).getMetadata().get("source_url"),
                    (double) hits.get(i).getMetadata().get("distance")))
            .toList();
}
```

## 4.8 Measuring retrieval, not vibes

The golden set is a CSV of 40 questions and the doc that should be retrieved. It is the only artefact that tells you whether a chunking change helped.

```csv
question,expected_doc_id
How do I rotate the Stripe webhook secret?,runbook-stripe-webhooks
What is the retention window for audit logs?,policy-audit-retention
Why does the export job fail on Sundays?,runbook-export-scheduler
```

```java
@ParameterizedTest
@CsvFileSource(resources = "/eval/golden-questions.csv", numLinesToSkip = 1)
void recall_at_5_meets_the_bar(String question, String expectedDocId) {
    var hits = retriever.search(question, TENANT, 5);
    var docIds = hits.stream().map(h -> h.getMetadata().get("doc_id")).toList();
    softly.assertThat(docIds).contains(expectedDocId);
}
```

Run it as a normal test. When recall drops below the bar, the build fails, and the person who changed the splitter finds out in CI rather than in a support ticket three weeks later.

:::tip[Build the golden set from real questions]
Pull 40 questions from your support queue with the page the human actually used. Synthetic questions ("What does document X say?") are easy to retrieve and teach you nothing.
:::

## 4.9 What you get back

A grounded answer, a refusal, and the rows behind both.

```http
POST /api/v1/ask HTTP/1.1
Content-Type: application/json

{"question": "How do I rotate the Stripe webhook secret?", "tenantId": "8c2f0b44-...-1a"}
```

```json
{
  "answer": "Rotate it in Stripe under Developers → Webhooks, then update the value in Vault at `payments/stripe/webhook_secret` and restart the payments worker [1]. The old secret stays valid for 24 hours [2].",
  "grounded": true,
  "citations": [
    {"docId": "runbook-stripe-webhooks", "title": "Rotating Stripe webhook secrets", "url": "https://wiki/runbooks/stripe-webhooks", "score": 0.87},
    {"docId": "policy-secret-rotation", "title": "Secret rotation policy", "url": "https://wiki/policies/secret-rotation", "score": 0.71}
  ],
  "usage": {"inputTokens": 2140, "outputTokens": 96},
  "retrievalMs": 74,
  "totalMs": 1180
}
```

The same endpoint when the corpus does not cover the question — 42 ms, because the model is never called:

```json
{
  "answer": "I could not find this in the documentation.",
  "grounded": false,
  "citations": [],
  "retrievalMs": 39,
  "totalMs": 42
}
```

What retrieval actually returned for the first question, before the prompt was built:

```output
score  doc_id                      chunk  title
0.87   runbook-stripe-webhooks     2      Rotating Stripe webhook secrets
0.71   policy-secret-rotation      0      Secret rotation policy
0.63   runbook-stripe-webhooks     1      Rotating Stripe webhook secrets
0.58   runbook-payments-deploy     4      Payments deploy checklist
```

Three of those become `[1] [2]` in the prompt, in score order — which is why the answer's citation numbers are stable across runs even when the model's prose is not.

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `AskService` | question + tenant | `Answer` | 2 citations |
| `EmbeddingModel` | 43-char question | 1,536 floats | 18 ms |
| `VectorStore` | vector, `topK=20`, tenant filter | `List<Document>` | 20 hits, 4 above 0.55 |
| `ChatClient` | 2,140-token prompt | 96-token answer | 1,102 ms |
| `Citation` mapper | hit metadata | `docId`, `title`, `url`, `score` | `runbook-stripe-webhooks` |

:::note[The number that matters]
`retrievalMs` 74 against `totalMs` 1180. Retrieval is 6% of the latency and about 90% of the answer quality. When someone proposes a faster model to fix bad answers, this table is the reply.
:::



## 4.10 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Chunk boundary splits a table | Answers cite the page but misquote numbers | Smaller chunks for tables; keep headers with each chunk |
| Stale index | Answer cites a deleted page | Nightly job deletes by `doc_id`; monitor `max(embedded_at)` |
| Embedding model changed | All scores shift, recall collapses | Version column + blue/green re-index (section 12) |
| Context overflows the window | 400 from provider | Budget the context: `topK × chunk size` must fit |
| Retrieval returns 20 near-duplicates | Answer repeats itself | Deduplicate by `content_hash` before prompt assembly |

## 4.11 Definition of done

- [ ] Two pipelines in separate classes, with separate timeouts and metrics.
- [ ] Ingestion is idempotent and tested by running it twice on the same doc.
- [ ] Tenant filter present, with a test that proves cross-tenant leakage is impossible.
- [ ] Refusal path returns before the model is called.
- [ ] Golden set of ≥ 40 real questions with recall@5 asserted in CI.
- [ ] `content_hash` and `embedded_at` populated; a query for stale docs exists in the ops runbook.
- [ ] Chunk size documented in the ADR with the reason.

:::exercise[Exercise 04.1 · Score the retrieval design]{id="scorecard" labels="Idempotent ingestion,Tenant isolation,Structural refusal,Golden-set recall test,Context budgeting,Stale-index monitoring" scale="4"}
:::

Next: the assistant gets hands. Tool calling, session memory, and a human in the loop before anything is written.
