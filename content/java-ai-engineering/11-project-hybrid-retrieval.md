---
section: "11"
title: "Project 3.2 — Hybrid retrieval and a reranker that pays for itself"
kicker: "Track 3 · Vector search"
abstract: "Dense retrieval is bad at exact identifiers and keyword search is bad at paraphrase. Fuse them, then add a cross-encoder — and prove with nDCG that the extra 150 ms bought something."
time: "26 min"
order: 11
outcomes:
  - "Diagnose which query classes dense retrieval fails"
  - "Fuse ranked lists with RRF and explain why not score blending"
  - "Add a cross-encoder reranker behind a latency budget"
  - "Decide with nDCG whether to keep it"
---

## 11.1 Brief

The retrieval service from project 3.1 is live. Support reports two complaints, both true:

- Searching for `ERR_4417` returns nothing useful. The error code appears in 12 pages; the embedding model treats it as noise.
- Searching "why does my export fail on Sunday" returns the scheduler page, but at rank 7, behind three pages that merely mention exports.

Build a hybrid path for the first and a reranker for the second. Keep both behind a flag, and decide with measurement.

## 11.2 Acceptance criteria

1. A keyword index over `content` with `websearch_to_tsquery` and `ts_rank_cd`.
2. Fusion by RRF (`k=60`), with a configurable candidate depth per retriever (default 50).
3. A reranker over the top 20 fused candidates, top 5 returned, with a hard 200 ms timeout.
4. nDCG@10 reported for dense-only, hybrid, and hybrid+rerank on the same 100 cases.
5. A query classifier is *not* used; one code path serves all queries.
6. The reranker is behind `retrieval.rerank.enabled`, default off in production until the report justifies it.
7. Every search response reports which path served it, in a response header and a metric.

## 11.3 Why dense retrieval fails on identifiers

An embedding model maps text to a point in a space where *meaning* is close. `ERR_4417` has almost no meaning; it is a token. Its nearest neighbours are other error codes and the word "error". Meanwhile a page that contains the exact string in a table cell may be far away in embedding space, because the surrounding prose is about something else.

| Query class | Dense | Keyword | Winner |
| --- | --- | --- | --- |
| Paraphrase ("export fails on Sunday") | good | poor | dense |
| Exact identifier (`ERR_4417`) | poor | good | keyword |
| Rare proper noun (internal product name) | poor | good | keyword |
| Long natural question | good | medium | dense |
| Code snippet | poor | good | keyword |

You cannot know the class at query time reliably — classifiers get this wrong often enough to matter — so run both and fuse. The cost is one extra SQL query, typically 5–15 ms.

## 11.4 Fusion

```java
record Ranked(String chunkId, String text, JsonNode metadata, double score) {}

@Component
class HybridRetriever {

    private static final int RRF_K = 60;

    List<Ranked> search(SearchQuery q, float[] vector, int depth, int topK) {
        var dense = denseRetriever.search(q, vector, depth);      // ORDER BY embedding <=> ?
        var keyword = keywordRetriever.search(q, depth);          // ORDER BY ts_rank_cd DESC

        Map<String, Double> fused = new HashMap<>();
        Map<String, Ranked> byId = new HashMap<>();

        fuse(dense, fused, byId);
        fuse(keyword, fused, byId);

        return fused.entrySet().stream()
                .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
                .limit(topK)
                .map(e -> byId.get(e.getKey()))
                .toList();
    }

    private void fuse(List<Ranked> list, Map<String, Double> fused, Map<String, Ranked> byId) {
        for (int rank = 0; rank < list.size(); rank++) {
            var hit = list.get(rank);
            byId.putIfAbsent(hit.chunkId(), hit);
            fused.merge(hit.chunkId(), 1.0 / (RRF_K + rank + 1), Double::sum);
        }
    }
}
```

:::key[Why RRF, in one paragraph]
Cosine similarity and `ts_rank_cd` are on different scales, respond differently to query length, and change when you change the embedding model. RRF uses only the *order* of each list, so it needs no normalisation, no tuning, and no recalibration after a model swap. The `k=60` constant damps the influence of top ranks so one retriever cannot dominate on a single confident hit.
:::

:::warn[Common error 11.4.a — fusing before deduplication]
The same chunk arrives from both retrievers with two different ids if your keyword table and vector table disagree on primary keys. Deduplicate on a stable identity — `(doc_id, chunk_index)` — before fusion, or the top 5 becomes three duplicates of one page.
:::

## 11.5 The reranker

A cross-encoder scores `(query, chunk)` pairs jointly. It is much more accurate than comparing two independent embeddings, and much slower: one forward pass per candidate.

```java
@Component
class CrossEncoderReranker {

    private final RerankClient client;       // Cohere, Jina, or a local BGE reranker

    List<Ranked> rerank(String query, List<Ranked> candidates, int topK, Duration budget) {
        if (candidates.size() <= 1) return candidates;

        var request = new RerankRequest(query, candidates.stream().map(Ranked::text).toList(), topK);
        try {
            var response = client.call(request).orTimeout(budget.toMillis(), MILLISECONDS).join();
            return response.results().stream()
                    .map(r -> candidates.get(r.index()).withScore(r.relevanceScore()))
                    .sorted(Comparator.comparingDouble(Ranked::score).reversed())
                    .toList();
        } catch (CompletionException | TimeoutException e) {
            metrics.counter("retrieval.rerank.timeout").increment();
            return candidates.stream().limit(topK).toList();    // degrade to fusion order
        }
    }
}
```

Two rules in that method are the difference between a feature and an outage: a **hard timeout** (a reranker that hangs must not hold the request), and **graceful degradation** to fusion order (a reranker outage should cost quality, not availability).

## 11.6 The decision, in numbers

Same 100 cases, same corpus. These are the columns your report needs:

| Configuration | nDCG@10 | Recall@20 | p50 | p95 | Cost / 1k queries |
| --- | --- | --- | --- | --- | --- |
| Dense only, topK 20 | 0.61 | 0.86 | 62 ms | 95 ms | 1 embedding |
| Hybrid RRF, depth 50 | 0.74 | 0.91 | 74 ms | 118 ms | 1 embedding + 2 SQL |
| Hybrid + rerank 20→5 | 0.83 | 0.93 | 210 ms | 268 ms | + 20 rerank units |

The reranker is worth it here: +0.09 nDCG for +130 ms p50. On an interactive search box that is a good trade. On an assistant that then spends 900 ms generating, it is invisible. On a 50 ms autocomplete, it is disqualifying.

:::tip[Decide per surface, not per service]
Expose `topK` and a `rerank` flag on the API and let each caller choose. The search box wants 50 ms and no rerank; the assistant wants quality and can afford 200 ms. One service, two configurations, measured separately.
:::

## 11.7 The metrics that catch a regression

```java
meters.timer("retrieval.search", "path", path, "corpus", corpus).record(duration);
meters.counter("retrieval.rerank.timeout").increment();
meters.distributionSummary("retrieval.candidates", "path", path).record(candidates.size());
```

Track `path` as a tag (`dense`, `hybrid`, `hybrid+rerank`) so the dashboard shows the latency and nDCG of each, not an average of three different things.

## 11.8 What you get back

The same query served by three paths, with the response header telling you which one you got.

```http
POST /v1/search HTTP/1.1
Content-Type: application/json
X-Retrieval-Path: hybrid+rerank

{"query": "ERR_4417 export fails on Sunday", "topK": 5, "rerank": true}
```

```json
{
  "hits": [
    {"chunkId": 88213, "docId": "runbook-export-scheduler", "score": 0.941, "rerankScore": 0.941, "rankDense": 7, "rankKeyword": 1},
    {"chunkId": 88214, "docId": "runbook-export-scheduler", "score": 0.902, "rerankScore": 0.902, "rankDense": 3, "rankKeyword": 2},
    {"chunkId": 90110, "docId": "errors/reference", "score": 0.611, "rerankScore": 0.611, "rankDense": 12, "rankKeyword": 3}
  ],
  "path": "hybrid+rerank",
  "timings": {"denseMs": 41, "keywordMs": 6, "fusionMs": 1, "rerankMs": 164, "totalMs": 212},
  "candidates": {"dense": 50, "keyword": 50, "fused": 20, "returned": 3}
}
```

Note `rankDense: 7` against `rankKeyword: 1` — the exact error code was found by the keyword index and buried by the embedding, which is the whole argument for this project in one line of JSON.

The three configurations on the same query, which is how you decide whether the reranker stays:

```output
dense only        rank of the right page: 7    total 41ms
hybrid RRF        rank of the right page: 1    total 48ms
hybrid + rerank   rank of the right page: 1    total 212ms
```

For this query the reranker adds 164 ms and changes nothing — the fusion already put the right page first. Across 100 cases it moves nDCG from 0.74 to 0.83, because it earns its keep on the *ambiguous* queries, not this one. That is why you measure a set and not a query.

The degradation path, when the reranker times out — same request, no error, slightly worse ordering:

```json
{
  "path": "hybrid+rerank-degraded",
  "timings": {"denseMs": 44, "keywordMs": 5, "fusionMs": 1, "rerankMs": 200, "totalMs": 250},
  "note": "rerank budget exceeded, returned fusion order"
}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `HybridRetriever` | query + vector | fused candidates | 20 from 100 |
| `DenseRetriever` | vector, depth 50 | ranked list | 41 ms |
| `KeywordRetriever` | query, depth 50 | ranked list | 6 ms |
| `RrfFuser` | two lists | scored union | 1 duplicate dropped |
| `CrossEncoderReranker` | query + 20 texts | top 5 scored | 164 ms |

:::warn[The reranker that "makes it better"]
Run the same 100 cases with and without. If nDCG moves less than about 0.03, you have bought 150 ms and a new dependency for nothing — and you now have a component to page someone about at 3 a.m. The flag exists so that decision is reversible without a deploy.
:::



## 11.9 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Reranker slow or down | p95 doubles, then errors | 200 ms timeout, degrade to fusion order |
| `ts_rank_cd` floods results with one long doc | Keyword list is all one page | Normalise by length, cap chunks per doc at 2 |
| Fusion double-counts | Duplicates in top 5 | Deduplicate by `(doc_id, chunk_index)` before fusion |
| Keyword index stale | New pages not findable by identifier | Trigger update with the row insert, not a nightly job |
| Reranker model changed | nDCG shifts with no code change | Pin the reranker version; record it in the report |

## 11.10 Definition of done

- [ ] Keyword index maintained by trigger, not by batch.
- [ ] RRF fusion with `k=60`, depth and `topK` configurable per caller.
- [ ] Reranker with a hard timeout and a documented degradation path.
- [ ] nDCG@10, recall@20, p50/p95 and cost per configuration in one table.
- [ ] `path` tag on every metric.
- [ ] A flag to disable reranking without a deploy.

:::exercise[Exercise 11.1 · Grade the retrieval path]{id="checklist" items="Keyword index updated on insert;Deduplication before fusion;RRF with documented k;Reranker hard timeout;Degradation to fusion order;nDCG measured per configuration;Flag to disable reranking"}
:::

Next: the corpus changes, the embedding model changes, and none of it may cause downtime. That is a pipeline problem, not a search problem.
