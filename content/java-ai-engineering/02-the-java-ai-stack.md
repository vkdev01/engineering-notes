---
section: "2"
title: "The Java AI stack, layer by layer"
kicker: "Foundations"
abstract: "Five libraries look like five competing answers. They are layers of one answer: a model client, an orchestration shape, a retrieval substrate, a tool protocol and a concurrency model. Map them once and the rest of the course is application."
time: "14 min"
order: 2
outcomes:
  - "Place any Java AI library in one of five layers"
  - "Choose between Spring AI and LangChain4j with a written reason"
  - "Trace one request through all five layers"
---

An AI feature in Java is not one dependency. It is a stack, and the layers have different lifetimes: your database outlives your framework, and your framework outlives your model provider. Getting the layers right is what lets you change the model in a quarter without rewriting the service.

## 2.1 The five layers

```mermaid
flowchart TB
    subgraph L5["Layer 5 — Interface"]
        HTTP["REST / SSE endpoints"]
        MCP["MCP tools and resources"]
        UI["Internal UI or agent client"]
    end
    subgraph L4["Layer 4 — Orchestration"]
        CC["ChatClient / AiServices"]
        ADV["Advisors · retrieval · tools · memory"]
        GUARD["Guardrails · budgets · approval"]
    end
    subgraph L3["Layer 3 — Retrieval substrate"]
        EMB["Embedding model"]
        VS["Vector store (pgvector)"]
        HYB["Keyword index + fusion"]
        RER["Reranker"]
    end
    subgraph L2["Layer 2 — Model access"]
        CLIENT["Chat / embedding client"]
        RES["Timeouts · retry · circuit breaker"]
        OBS["Metrics · spans · token counts"]
    end
    subgraph L1["Layer 1 — Runtime"]
        VT["Virtual threads"]
        SC["Structured concurrency"]
        POOL["Connection pool (the real limit)"]
    end
    L5 --> L4 --> L3 --> L2 --> L1
```

Read it top-down for a request, bottom-up for a capacity problem. The two mistakes this map prevents:

- **Putting orchestration in the controller.** A controller that builds a prompt string, calls the model, parses JSON and writes to the database cannot be tested, cannot be reused by an MCP tool, and cannot be observed. Layers 4 and 5 are separate for that reason.
- **Treating the vector store as a cache.** It is a source of truth about your corpus. It needs migrations, backups and a re-embedding path — which is exactly why track 3 exists.

## 2.2 Spring AI or LangChain4j

Both are mature, both are Apache-2.0, both support the same providers and vector stores. The choice is about shape, not capability.

| Dimension | Spring AI 2.1 | LangChain4j 1.24 |
| --- | --- | --- |
| Idiom | Spring beans, auto-configuration, `ChatClient` fluent API | Declarative interfaces (`AiServices`) and explicit builders |
| Best fit | Adding AI to an existing Spring service | A library, a CLI, or a service where you want the wiring visible |
| Memory | Session API (append-only log, turn-aware compaction) | `ChatMemory` with a store; message-window or token-window |
| Retrieval | `VectorStore` + advisors (`QuestionAnswer`, `RetrievalAugmentation`) | `ContentRetriever` + `RetrievalAugmentor` pipeline |
| Tools | `@Tool` methods registered as `ToolCallback` | `@Tool` methods on an `AiServices` builder |
| MCP | Server and client starters on the MCP Java SDK | MCP support via the same SDK |
| Testing | `ChatModel` mock beans; observation registry | `langchain4j-test` captures AI Service calls; mock models |
| Boot coupling | Requires Spring Boot (4.2 for 2.1) | Framework-agnostic; works in Quarkus, Micronaut, plain `main` |

:::key[The decision rule]
If the host application is Spring Boot and the team already owns the bean graph, use Spring AI: you inherit configuration, health checks and observability for free. If the AI code must run inside something you do not control — a library, a batch job, a Quarkus service — use LangChain4j. Writing both is a legitimate answer, in different modules, because the domain layer should not import either.
:::

:::warn[Common error 2.2.a]
Choosing a framework by the vector store it supports. Both support pgvector, Milvus, Qdrant, Elasticsearch and a dozen more. Choose by the shape of your codebase; choose the vector store by your operational reality — you already run Postgres far more often than you already run a vector database.
:::

## 2.3 One request, five layers

The same path appears in every track, with different names for the boxes. Learn it here and the code in later sections will read as a variation.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant S as Service (L5)
    participant O as Orchestrator (L4)
    participant R as Retriever (L3)
    participant M as Model client (L2)
    participant T as Runtime (L1)
    C->>S: POST /answers {question, tenantId}
    S->>O: answer(question, tenant)
    O->>M: embed(question)
    M-->>O: vector[1536]
    O->>R: search(vector, tenant, topK=20)
    R-->>O: 20 chunks + scores
    O->>O: budget check · prompt assembly
    O->>T: acquire permit (bounded)
    O->>M: chat(prompt, tools, timeout=20s)
    M-->>O: answer + tool calls + usage
    O->>O: validate · redact · record tokens
    O-->>S: Answer{dto, citations, cost}
    S-->>C: 200 JSON or SSE stream
```

Three things in that diagram are the difference between a demo and a service, and none of them are the model call:

- **The permit.** Concurrency is bounded before the model is called, at the resource that actually runs out — usually the HTTP client's connection pool, not the thread pool.
- **The budget check.** Tokens are counted before the request leaves, so a pathological prompt fails fast and cheaply.
- **The usage record.** Every call writes tokens in and out, latency and model name. Without it you cannot answer "what does this feature cost" and you will find out from finance.

## 2.4 The repository shape this course assumes

```text
ai-spring-services/
  pom.xml                      BOM + modules
  triage/                      project 1.1
    pom.xml
    src/main/java/.../triage/
      TriageController.java
      TriageService.java
      TriageResult.java        the typed contract
      TriageConfig.java
    src/main/resources/
      prompts/triage.st          prompt as a resource, not a string
    src/test/java/...           fake model, slice test, container test
  docs-rag/                    project 1.2
  tool-agent/                  project 1.3
  ai-observability/            project 1.4
```

Two rules make this shape work:

1. **Prompts live in resources, versioned with the code.** A prompt in a `String` literal cannot be reviewed in a diff, A/B tested, or rolled back independently of a jar.
2. **The typed contract is a record in the domain package.** `TriageResult`, `Answer`, `Chunk` — the rest of the application depends on these, not on the framework's `ChatResponse`.

## 2.5 The architecture decision record

Every project starts with a one-page ADR. It takes ten minutes and saves an argument later. Keep it in `docs/adr/0003-retrieval-strategy.md`.

```markdown
# ADR 0003 — Retrieval strategy for the docs assistant

Status: accepted · 2026-11-24

## Context
8,400 internal pages, 40 queries/minute at peak, answers must cite a page.
Postgres 17 with pgvector is already operated by the platform team.

## Decision
Dense retrieval over pgvector (HNSW, cosine) with a keyword fallback,
fusion by reciprocal rank, and no reranker in v1.

## Consequences
- No new infrastructure; index rebuild is a normal migration.
- Recall on exact identifiers (error codes, ticket ids) is weak until
  the keyword index lands in v2 — accepted, tracked as RET-114.
- Reranker deferred: adds 80–200 ms per query for an expected gain that
  we cannot yet measure. Revisit after the eval harness exists.
```

:::tip[Write the consequence you dislike]
The "consequences" section is where an ADR earns its keep. If every consequence is positive, you have written marketing, and the next engineer will discover the downside at the worst possible moment.
:::

## 2.6 What each track proves

| Track | The artefact you end with | The interview sentence it earns |
| --- | --- | --- |
| Spring AI | A typed, tested AI endpoint in an existing service | "I put a model call behind a validated DTO and a fake-model test." |
| LangChain4j | An AI feature expressed as an interface | "My prompt has a signature and a compiler." |
| Vector search | A retrieval service with a re-embedding path | "I can change embedding models without downtime." |
| MCP | A permissioned tool surface for any model | "I exposed our order service to agents with per-caller authz." |
| Virtual threads | A fan-out orchestrator with a capacity model | "I bound concurrency at the pool, then load-tested the pool size." |

:::qa[If Spring AI 2.1 needs Spring Boot 4.2, and my company is on Boot 3.5, what do I do?]
Stay on Spring AI 1.1.x, which supports Boot 3.5, and plan the Boot 4 upgrade as a separate project. Do not mix a Boot 4 BOM into a Boot 3 application to get a newer AI library — the failure is a `NoSuchMethodError` at runtime, not at compile time. Spring Boot 3.5 left OSS support on 30 June 2026, so the upgrade is on a clock anyway.
:::

Next: the first Spring AI project — a triage endpoint that returns a typed object, and a test that proves it cannot return garbage.
