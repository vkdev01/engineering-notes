---
section: "8"
title: "Project 2.2 — Retrieval and tools in a library"
kicker: "Track 2 · LangChain4j"
abstract: "A retrieval-augmented interface with a query pipeline you can see: rewrite, retrieve, fuse, then generate. Plus two tools, and a router that decides whether a question needs retrieval at all."
time: "28 min"
order: 8
outcomes:
  - "Build a ContentRetriever over pgvector without Spring"
  - "Compose a RetrievalAugmentor with query transformation and fusion"
  - "Route questions between retrieval, tools and plain chat"
  - "Recognise when retrieval is the wrong answer"
---

## 8.1 Brief

The shared library needs to answer questions about a product catalogue: 3,200 items, prices, stock and compatibility rules. Half the questions are lookups ("does X fit Y?"), half are explanations ("what changed in the 2026 range?"), and a few need live stock from an API.

One interface, three capabilities, and a visible decision about which to use.

```mermaid
flowchart TB
    Q["Question"] --> R{"Router"}
    R -->|"live state"| T["Tools: stock, price"]
    R -->|"explanation"| RW["Query rewrite<br/>(history-aware)"]
    R -->|"greeting / meta"| CH["Plain chat, no retrieval"]
    RW --> RET["ContentRetriever<br/>topK=15"]
    RET --> FUSE["RRF fusion<br/>dense + keyword"]
    FUSE --> GEN["Generator with citations"]
    T --> GEN
    CH --> GEN
    GEN --> OUT["Answer + sources"]
```

## 8.2 Acceptance criteria

1. `CatalogueAssistant.ask(question)` answers with sources for explanatory questions and live values for stock questions.
2. A follow-up ("and the 2026 one?") is rewritten into a standalone query before retrieval — a test asserts the rewrite is used.
3. Retrieval is dense over pgvector plus keyword over `tsvector`, fused by reciprocal rank.
4. If no chunk scores above `0.55`, the answer states that the catalogue has no such item.
5. Stock answers carry a `fetchedAt` timestamp; the model may not restate a stock number it saw earlier in the conversation.
6. Two tools, both read-only; no tool in this project writes.

## 8.3 The store and retriever

```java
EmbeddingStore<TextSegment> store = PgVectorEmbeddingStore.builder()
        .host("localhost").port(5432)
        .database("catalogue").user("app").password(env("DB_PASSWORD"))
        .table("catalogue_embeddings")
        .dimension(1536)
        .createTable(true)
        .build();

ContentRetriever dense = EmbeddingStoreContentRetriever.builder()
        .embeddingStore(store)
        .embeddingModel(embeddingModel)
        .maxResults(15)
        .minScore(0.55)
        .dynamicFilter(query -> metadataFilter(query))
        .build();
```

```java
RetrievalAugmentor augmentor = DefaultRetrievalAugmentor.builder()
        .queryTransformer(new CompressingQueryTransformer(chatModel))   // history-aware rewrite
        .contentRetriever(dense)
        .contentAggregator(ReciprocalRankFuser.builder().build())
        .build();
```

:::note[Note 8.3.a — why the rewrite matters]
A follow-up question is usually meaningless alone: "and the 2026 one?" embeds to nothing useful. `CompressingQueryTransformer` asks a cheap model to turn the conversation plus the follow-up into one standalone query. It costs one small call per turn and typically moves follow-up recall more than any embedding upgrade.
:::

## 8.4 Hybrid retrieval without a second database

You do not need Elasticsearch to add keyword search. Postgres already has full-text search, and reciprocal rank fusion only needs the two ranked lists.

```sql
ALTER TABLE catalogue_embeddings
  ADD COLUMN content_tsv tsvector
  GENERATED ALWAYS AS (to_tsvector('english', content)) STORED;

CREATE INDEX catalogue_tsv ON catalogue_embeddings USING gin (content_tsv);
```

```java
List<TextSegment> keyword(String query, int k) {
    return jdbc.query("""
            SELECT content, metadata, ts_rank(content_tsv, websearch_to_tsquery(?)) AS rank
            FROM catalogue_embeddings
            WHERE content_tsv @@ websearch_to_tsquery(?)
            ORDER BY rank DESC
            LIMIT ?
            """,
            (rs, i) -> TextSegment.from(rs.getString("content"), toMetadata(rs.getString("metadata"))),
            query, query, k);
}
```

Fusion, by hand, is eleven lines and no new infrastructure:

```java
static List<TextSegment> rrf(List<TextSegment> dense, List<TextSegment> keyword, int k) {
    Map<String, Double> score = new HashMap<>();
    Map<String, TextSegment> byId = new HashMap<>();

    for (var list : List.of(dense, keyword)) {
        for (int rank = 0; rank < list.size(); rank++) {
            var seg = list.get(rank);
            String id = sha256(seg.text());
            byId.putIfAbsent(id, seg);
            score.merge(id, 1.0 / (60 + rank + 1), Double::sum);   // k = 60
        }
    }
    return score.entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .limit(k)
            .map(e -> byId.get(e.getKey()))
            .toList();
}
```

:::key[Why RRF instead of score blending]
Cosine similarity and `ts_rank` are not on the same scale and change when you change the embedding model. Reciprocal rank fusion uses only the *order* of each list, so it survives a model swap and needs no tuning. It is the correct default; weighted score blending is an optimisation you reach for only after measuring.
:::

## 8.5 Tools and the router

```java
public class StockTools {

    private final StockClient stock;

    @Tool("Returns the current stock level and warehouse for a SKU. Use for any question about availability.")
    public StockLevel stockLevel(@P("SKU, e.g. SKU-8841") String sku) {
        return stock.fetch(sku);
    }

    @Tool("Returns the current list price for a SKU. Prices change weekly.")
    public Money price(@P("SKU, e.g. SKU-8841") String sku) {
        return stock.price(sku);
    }
}
```

```java
public interface CatalogueAssistant {

    @SystemMessage("""
            Answer from the retrieved catalogue context and the tools.
            For stock or price, always call the tool — never repeat a number from earlier
            in the conversation, because it may be stale.
            If the catalogue has no matching item, say so plainly.
            """)
    String ask(@MemoryId String conversationId, @UserMessage String question);
}
```

```java
CatalogueAssistant assistant = AiServices.builder(CatalogueAssistant.class)
        .chatModel(chatModel)
        .chatMemoryProvider(id -> MessageWindowChatMemory.withMaxMessages(12))
        .retrievalAugmentor(augmentor)
        .tools(new StockTools(stockClient))
        .build();
```

Routing: the cheapest correct router is not a classifier. Give the model the tools, tell it when to use them, and let tool calling be the router — the model emits a tool call for stock and generates from context otherwise. Add an explicit classifier only when you can show the model gets it wrong on a labelled set.

| Question shape | Path | Cost |
| --- | --- | --- |
| "Does the A4 bracket fit the 2026 rail?" | Retrieve + generate | 1 embedding + 1 chat |
| "How many SKU-8841 in Pune?" | Tool call + generate | 1 chat (2 rounds) |
| "What did you just say?" | Chat with memory | 1 chat |
| "Thanks" | Chat, retrieval skipped by prompt | 1 chat, small |

## 8.6 What you get back

One question through the pipeline, with the intermediate lists visible. This is the trace to print when someone asks why hybrid retrieval is worth the second query.

```java
var answer = assistant.ask("conv-77", "Does the A4 bracket fit the 2026 rail?");
System.out.println(answer);
```

```output
Yes — the A4 bracket (SKU-8841) fits every 2026 rail profile, including the slim rail.
It mounts with the same two M5 bolts as the 2025 range. [1]

Sources:
[1] Rail compatibility matrix, 2026 range — catalogue/rails/compat-2026
```

The two ranked lists before fusion, for a follow-up question ("and the 2026 one?"):

```output
dense (topK 5)                      keyword (topK 5)
1. doc-rail-2025      0.81          1. doc-rail-2026      0.0971
2. doc-mounting-kit   0.76          2. doc-rail-compat     0.0912
3. doc-rail-2026      0.68          3. doc-rail-2025      0.0844
4. doc-bolt-spec      0.61          4. doc-bolt-spec       0.0503
5. doc-rail-compat    0.58          5. doc-mounting-kit    0.0311
```

After query rewrite and RRF fusion, with the arithmetic shown — this is why the 2026 page wins even though it was third in the dense list:

```output
doc-rail-2026    1/(60+3) + 1/(60+1)  = 0.01587 + 0.01639 = 0.03226   ← rank 1
doc-rail-2025    1/(60+1) + 1/(60+3)  = 0.01639 + 0.01587 = 0.03226   ← tie, dense order wins
doc-rail-compat  1/(60+5) + 1/(60+2)  = 0.01538 + 0.01613 = 0.03151
doc-bolt-spec    1/(60+4) + 1/(60+4)  = 0.01563 + 0.01563 = 0.03125
```

The rewritten query the transformer produced, without which the follow-up retrieves the 2025 rail:

```output
in:  "and the 2026 one?"
out: "Does the A4 bracket fit the 2026 rail?"
```

A live-stock question takes the tool path instead, and the answer carries the timestamp rather than a remembered number:

```output
event: tool  stockLevel(sku=SKU-8841)
result: {sku: SKU-8841, warehouse: PUN-2, qty: 148, fetchedAt: 2026-11-26T09:41:12Z}

answer: 148 units are in stock at the Pune warehouse (PUN-2) as of 09:41 IST.
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `CatalogueAssistant` | `conv-77`, question | `String` answer | 2 sentences |
| `CompressingQueryTransformer` | history + follow-up | standalone query | 41 chars |
| `ContentRetriever` | query | 15 `TextSegment` | 5 above 0.55 |
| `ReciprocalRankFuser` | two lists | 8 fused | 1 duplicate removed |
| `StockTools` | `SKU-8841` | `StockLevel` | 148 units |

:::warn[The tie at the top is not a bug]
RRF produced two identical scores because the lists are mirror images. Ties break by the order the first retriever returned, which is stable for a given corpus — but do not rely on it. If rank 1 versus rank 2 matters, that is the signal you need a reranker, not a different fusion constant.
:::



## 8.7 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Rewrite drops the subject | Follow-ups retrieve the wrong category | Assert the rewritten query in a test; cap rewrite length |
| Fusion buries an exact SKU match | Lookup questions answer vaguely | Boost keyword list; test with SKU-only queries |
| Stale stock number repeated | Wrong availability quoted | Prompt rule + tool-only answers for stock |
| Context too large after fusion | 400 or truncated answer | Cap fused results at 8 after fusion |
| Tool called with a SKU that does not exist | Exception in the tool | Return a typed "not found" so the model can recover |

## 8.8 Definition of done

- [ ] Dense and keyword retrievers, both returning ranked lists with metadata.
- [ ] RRF fusion with `k=60`, unit-tested on two hand-built lists.
- [ ] Query rewrite enabled and asserted in a follow-up test.
- [ ] Two read-only tools with descriptions that say when to use them.
- [ ] `minScore` refusal path tested.
- [ ] No framework dependency in the assistant interface.

:::exercise[Exercise 08.1 · Score the retrieval pipeline]{id="scorecard" labels="Query rewrite for follow-ups,Hybrid dense plus keyword,RRF fusion correctness,Refusal on empty context,Tool descriptions that route,No framework coupling" scale="4"}
:::

Next: how to prove any of this is better than the version you shipped last month.
