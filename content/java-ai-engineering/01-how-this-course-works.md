---
section: "1"
title: "How this course works"
kicker: "Orientation"
abstract: "A project-based course in five tracks. Every project has the same shape: a brief, an architecture, real code, tests, failure modes and a definition of done. Read this first so you know what 'finished' means."
time: "9 min"
order: 1
outcomes:
  - "Describe the five tracks and what each one proves you can build"
  - "Read a project brief and produce the artefacts it asks for"
  - "Apply the same production baseline to every project you write"
---

Most Java AI material is a hello-world wrapped around an API key. It compiles, it prints a paragraph, and it teaches you nothing you can defend in a design review. This course is the opposite: eighteen projects, each one small enough to finish in a weekend and structured enough to put in a portfolio.

The premise is the one a Java developer already lives inside — the enterprise system exists, it is already Java, and the question is how to put AI in it without a rewrite.

## 1.1 The five tracks

Each track maps to a direction the Java ecosystem actually moved in, not to a vendor's marketing.

| Track | Question it answers | Projects |
| --- | --- | --- |
| **Spring AI** | How do I add a model call to a Spring service I already have? | 4 |
| **LangChain4j** | How do I express an AI feature as a typed Java interface instead of a prompt string? | 3 |
| **Vector search** | How do I make retrieval fast, correct and re-indexable? | 3 |
| **MCP** | How do I expose my existing service to any model, safely? | 3 |
| **Virtual threads** | How do I call twenty models at once without a thread-pool bill? | 3 |
| **Capstone** | Do all five compose into one system a company would run? | 1 |

:::key[The through-line]
Every project in this course is a *service*, not a script. It has an HTTP or MCP boundary, a domain model, a test suite, a metric, a cost estimate and a failure mode it recovers from. The model call is one line inside it.
:::

## 1.2 The shape of a project

Every project chapter has the same eight parts. Learn the shape once and you can skim any chapter for the part you need.

1. **Brief** — the business problem, in one paragraph, with the constraint that makes it hard.
2. **Acceptance criteria** — numbered, testable statements. If you cannot write a test for it, it is not a criterion.
3. **Architecture** — a component diagram, and a data-flow or sequence diagram for the request path.
4. **Contracts** — the schema, the DTO, the tool signature, or the prompt file. Contracts before code.
5. **Implementation** — real Java, in files you would actually commit, with the version pins stated.
6. **Tests** — a unit test with a fake model, an integration test against a real dependency via Testcontainers, and one test that asserts a *quality* property, not just a shape.
7. **Failure modes** — a table of what breaks in production, how you detect it, and what the service does about it.
8. **Definition of done** — a checklist. Nothing is finished until every box is ticked.

:::tip[Work in a real repository]
Create one repository per track, not one per project: `ai-spring-services`, `ai-langchain4j`, `ai-retrieval`, `ai-mcp`, `ai-concurrency`. Inside, one Maven module per project. The module boundary forces you to notice when a project is secretly depending on another project's database.
:::

## 1.3 The production baseline

Every project is held to the same baseline. It is deliberately boring — that is the point. The interesting part of an AI service should be the retrieval, not the fact that nobody knows why it is slow.

| Concern | Standard applied in this course |
| --- | --- |
| Language | Java 25 (LTS). Virtual threads and structured concurrency are why. |
| Build | Maven with a `dependencyManagement` BOM; no floating versions in a module. |
| Framework | Spring Boot 4.2 for services; plain Java plus LangChain4j where Spring adds nothing. |
| Configuration | Typed `@ConfigurationProperties`, validated at startup. Never `@Value` scattered through classes. |
| Secrets | Environment or a secret manager. No key in `application.yml`, no key in a test resource. |
| Tests | JUnit 5, AssertJ, Testcontainers for anything with a database, a fake model for the unit layer. |
| Observability | Micrometer metrics, one span per model call, trace id in the log line, token counts on every call. |
| Failure | Explicit timeout on every network call, bounded retry with jitter, a circuit breaker on the model client. |
| Cost | A per-request token budget enforced in code, not in a dashboard someone checks on Monday. |
| Security | Input treated as untrusted, output treated as untrusted, tool calls authorised per user. |

:::warn[The baseline is not optional]
A project that works but has no timeout, no token budget and no test on the model boundary is not a project. It is a demo, and it will fail in the first week it sees real traffic — usually at 3 a.m., usually as an `OutOfMemoryError` from an unbounded retry loop.
:::

## 1.4 Versions this course targets

The Java AI stack moves faster than most enterprise stacks, so the versions are pinned and dated. Every code sample in this course was written against these.

| Component | Version | Released | Note |
| --- | --- | --- | --- |
| JDK | 25 (LTS) | Sep 2025 | Virtual threads final since 21; `synchronized` pinning fixed in 24 |
| Spring Boot | 4.2.0 | 19 Nov 2026 | Supports Java 17–27; opt-in OpenTelemetry semantic conventions |
| Spring AI | 2.1.0 | 20 Nov 2026 | Built on Boot 4.2; Session API replaces `ChatMemory` |
| LangChain4j | 1.24.0 | 18 Nov 2026 | `langchain4j-test` module for AI Service tests |
| MCP Java SDK | 2.2.0 | Nov 2026 | Adds the stateless 2026-07-28 revision in `io.modelcontextprotocol.modern` |
| PostgreSQL + pgvector | 17 / 0.8+ | — | HNSW and IVFFlat index types |

:::note[Note 1.4.a — why the pins matter]
Two of the five tracks changed their API in the last six months: Spring AI replaced `ChatMemory` with the Session API, and MCP added a stateless protocol revision that removes the `initialize` handshake. Code from a 2025 tutorial will compile and then behave differently. When you follow a blog post, check its date before its advice.
:::

## 1.5 How to grade yourself

At the end of each track, you should be able to do the following without notes. If you cannot, the project is not finished — go back rather than forward, because track 6 assumes all five.

- **Spring AI** — add a model call to an existing controller, make it return a typed object, and prove with a test that a malformed model reply does not reach your database.
- **LangChain4j** — turn a prompt into an interface with a signature, and test it without a network call.
- **Vector search** — explain why your index is HNSW and not IVFFlat, and re-embed the whole corpus without downtime.
- **MCP** — expose three tools to a client you do not control, with a per-caller permission check.
- **Virtual threads** — fan out to twenty model calls, bound concurrency at the scarce resource, and prove with a load test that latency did not collapse.

:::exercise[Exercise 01.1 · Score your starting point]{id="scorecard" labels="Spring Boot service experience,Retrieval and embeddings,LLM tool calling,Concurrency and load testing,Production observability" scale="4"}
:::

## 1.6 Reading order

The tracks are independent after section 2, but the order below front-loads the vocabulary you need.

- Sections 1–2 — orientation and the stack map. Read both.
- Sections 3–6 — Spring AI. Start here if you are a Spring developer; this is where the job is.
- Sections 7–9 — LangChain4j. Read second: the same ideas, expressed as interfaces, which is the better shape for a library.
- Sections 10–12 — vector search. Read before you build anything with RAG in it; most RAG failures are retrieval failures.
- Sections 13–15 — MCP. Read once your service already has tools worth exposing.
- Sections 16–18 — virtual threads and capacity. Read before you scale, not after.
- Sections 19–20 — capstone and the standards reference you will come back to.

Next section maps the whole stack so the five tracks stop looking like five unrelated libraries.
