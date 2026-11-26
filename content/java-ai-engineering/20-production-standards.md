---
section: "20"
title: "The standards reference"
kicker: "Reference"
abstract: "Testing strategy, security controls, observability conventions, CI pipeline, review checklist, version table and sources. The page you keep open in a second tab."
time: "18 min"
order: 20
outcomes:
  - "Apply one testing strategy across all five tracks"
  - "Check a service against a review list before asking for review"
  - "Name the version and the source for every claim you make"
---

## 20.1 Testing strategy

Four layers, each with a job. Most teams have only the first two, which is why quality regressions reach production.

| Layer | Speed | Runs on | What it proves |
| --- | --- | --- | --- |
| Unit, fake model | ms | every commit | Mapping, validation, defaults, error paths |
| Integration, Testcontainers | seconds | every PR | SQL, schema, indexes, migrations, RLS |
| Evaluation | minutes | prompt/retrieval paths + nightly | Quality: recall, faithfulness, refusal |
| Load and drill | minutes | before release | Capacity, timeouts, degraded modes |

```java
@Testcontainers
class RetrievalIT {
    @Container
    static PostgreSQLContainer<?> pg = new PostgreSQLContainer<>("pgvector/pgvector:pg17");

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        r.add("spring.datasource.url", pg::getJdbcUrl);
        r.add("spring.datasource.username", pg::getUsername);
        r.add("spring.datasource.password", pg::getPassword);
    }
}
```

:::tip[The three tests that catch most AI regressions]
A test that a malformed model reply never reaches the database. A test that a cross-tenant query returns zero rows. A test that the service answers when its model provider is down. Everything else is refinement.
:::

## 20.2 Security checklist

| Control | Where it lives | Test |
| --- | --- | --- |
| Per-tool authorisation | Gateway, per call | Cross-tenant argument denied |
| Approval on writes | Agent service | Write without token → no side effect |
| Input treated as data | Prompt assembly | Injection payload does not change tool args |
| Output validated | DTO mapping | Prose instead of JSON → fallback |
| Secrets from env | Config | No key in repo (scanner in CI) |
| PII redaction | Response path | Regex test on known formats |
| Tenant isolation | Database RLS | Query without tenant returns nothing |
| Budget caps | Orchestrator | Over-budget request → 413 |
| Audit trail | Gateway | Row per call, arguments hashed |
| Dependency pinning | Maven BOM | `mvn versions:display-dependency-updates` reviewed |

## 20.3 Observability conventions

Use the OpenTelemetry GenAI semantic conventions rather than inventing attribute names. Spring Boot 4.2 has opt-in support for them.

| Signal | Name | Attributes |
| --- | --- | --- |
| Span | `chat {model}` | `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens` |
| Metric | `gen_ai.client.token.usage` | `gen_ai.request.model`, `gen_ai.token.type` |
| Metric | `ai.request.duration` | `feature`, `outcome` |
| Metric | `ai.fanout.permits.in_use` | — |
| Log | one line per model call | `traceId`, `feature`, `model`, tokens, latency, outcome |

One rule: the trace id goes in the log line, and the log line does not contain the prompt. Prompts contain customer data; traces get sampled and shipped to a third party.

## 20.4 The CI pipeline

```yaml
stages:
  - build:        mvn -B verify -DskipITs
  - unit:         mvn -B test
  - integration:  mvn -B verify -Dgroups=integration
  - eval-smoke:   mvn -B verify -Dgroups=eval-smoke    # 20 cases, prompt paths only
  - security:     dependency-check, secret scan, container scan
  - package:      bootBuildImage
  - deploy-staging
  - eval-full:    nightly, 100 cases, median-of-three judge
```

Two rules that keep this honest: the eval gate triggers on *paths*, not on every push, and the full suite runs nightly so a slow regression is caught within a day rather than at release.

## 20.5 Review checklist

Paste this into the PR template. A reviewer who can answer all twelve without reading the whole diff is a reviewer who will actually review.

- [ ] Every network call has an explicit timeout.
- [ ] Every retry is bounded and has jitter; only one layer retries.
- [ ] The prompt is a versioned resource, not a string literal.
- [ ] The model's output is validated before it touches the database.
- [ ] Tenant identity comes from the token, not from the request body.
- [ ] Token counts are recorded, and a budget is enforced before the call.
- [ ] A test exists for the failure path, not only the happy path.
- [ ] No secret in code, config, test resource or log.
- [ ] New tools have a description stating when to use them, and a policy entry.
- [ ] Metrics and spans added for the new path.
- [ ] Cost impact estimated in the PR description.
- [ ] ADR updated if a decision changed.

## 20.6 Version table

Checked against upstream release notes on 26 November 2026.

| Component | Version | Date | Source |
| --- | --- | --- | --- |
| JDK | 25 LTS | Sep 2025 | Oracle release notes |
| Spring Boot | 4.2.0 | 19 Nov 2026 | spring.io release post |
| Spring AI | 2.1.0 | 20 Nov 2026 | spring.io release post, GitHub tag `v2.1.0` |
| LangChain4j | 1.24.0 | 18 Nov 2026 | GitHub release `1.24.0` |
| MCP Java SDK | 2.2.0 | Nov 2026 | GitHub release `v2.2.0` |
| MCP spec | 2026-07-28 | Jul 2026 | modelcontextprotocol.io |
| pgvector | 0.8+ | — | pgvector README |
| PostgreSQL | 17 | — | postgresql.org |

:::warn[Version drift is the norm here]
Spring AI moved 2.0 → 2.1 in five months and replaced `ChatMemory` with the Session API in the same window. MCP added a stateless protocol revision that removes the `initialize` handshake. Re-check this table before you start a project; the code in a six-month-old tutorial may compile and behave differently.
:::

## 20.7 Glossary

| Term | Meaning here |
| --- | --- |
| **Advisor** | A Spring AI interceptor around a model call: retrieval, memory, logging, guardrails |
| **AiServices** | LangChain4j's proxy factory that turns an interface into prompt + parse |
| **Chunk** | A retrievable unit of text, usually 300–800 tokens |
| **Content retriever** | LangChain4j's retrieval SPI |
| **Cross-encoder** | A reranker that scores query and chunk together; accurate, slow |
| **HNSW** | Graph-based approximate nearest-neighbour index; no training, high memory |
| **IVFFlat** | Cluster-based index; fast build, needs training data, degrades with inserts |
| **Little's law** | $$L = \lambda \times W$$ — concurrency, throughput and latency |
| **MCP** | Model Context Protocol: standard for exposing tools, resources and prompts to models |
| **Pinning** | A virtual thread stuck to its carrier; historically caused by `synchronized` |
| **RRF** | Reciprocal rank fusion: merge ranked lists by rank, not score |
| **Session** | Spring AI's append-only conversation log with turn-aware compaction |
| **Structured concurrency** | Subtasks that finish or are cancelled before the enclosing method returns |
| **Tool** | A function the model may call, described by a name, a description and a schema |

## 20.8 Sources

Primary documentation used for the versions and APIs in this course:

- Spring AI 2.1.0 release announcement — spring.io, 20 November 2026.
- Spring AI reference: Session Memory, Compaction, MCP 2026-07-28 servers and clients — docs.spring.io/spring-ai.
- Spring Boot 4.2.0 release announcement and release notes — spring.io, 19 November 2026.
- LangChain4j 1.24.0 release notes — github.com/langchain4j/langchain4j.
- MCP Java SDK 2.2.0 release notes and versioning policy — github.com/modelcontextprotocol/java-sdk.
- OWASP Top 10 for Large Language Model Applications.
- OpenTelemetry semantic conventions for generative AI.
- pgvector README: index types, operators, tuning.

## 20.9 Where to go next

- **Ship one project to production.** Track 1, project 1.1, in your real service, behind a flag. Everything else in this course is practice until one thing runs with real traffic.
- **Build the eval harness before the second feature.** It is the only thing that lets you change a prompt without fear.
- **Read your own audit log.** After a month, it will tell you which tools the model actually uses — usually fewer than you built, and not the ones you expected.
- **Then revisit the framework choice.** With one service in production, the Spring AI versus LangChain4j question stops being theoretical.

:::pull
The model is the least interesting part of the system. The contract, the bound, the budget and the audit are what make it a service.
:::
