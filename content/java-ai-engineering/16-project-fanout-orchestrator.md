---
section: "16"
title: "Project 5.1 — Fan out to twenty models, bound the right thing"
kicker: "Track 5 · Virtual threads"
abstract: "A research endpoint that asks eight sources in parallel and synthesises. Virtual threads make the fan-out cheap; a semaphore sized to the HTTP connection pool makes it safe. Without the second part you get faster failures, not faster answers."
time: "28 min"
order: 16
outcomes:
  - "Fan out blocking model calls on virtual threads"
  - "Bound concurrency at the scarce resource, not the thread pool"
  - "Handle partial failure with structured concurrency"
  - "Explain why a bigger thread pool is the wrong fix"
---

## 16.1 Brief

An internal research endpoint takes a question, sends it to eight specialist prompts (financials, risks, competitors, filings, news, patents, hiring, supply chain), then synthesises one answer. Each call takes 2–6 seconds.

Sequentially that is 20–40 seconds. In parallel it should be 6. The naive parallel version — `Executors.newFixedThreadPool(200)` — works in staging and then melts the provider's rate limit and your connection pool in production.

:::key[The insight this project exists to teach]
Virtual threads remove the *thread* as the limit on concurrency. They do not remove the limit. The limit moves to whatever is scarce: HTTP connections, provider rate limits, database connections, memory for buffers. You must find it and bound it explicitly, or virtual threads will simply help you hit it faster.
:::

## 16.2 Acceptance criteria

1. Eight calls in parallel, total latency ≈ the slowest call, not the sum.
2. Concurrency bounded by a `Semaphore` sized from configuration, not by a thread pool size.
3. A single failing source does not fail the response; the answer notes which sources were missing.
4. A hard deadline of 15 s for the whole fan-out; unfinished tasks are cancelled.
5. One span per source call, with the parent span for the fan-out.
6. A load test at 20 concurrent requests demonstrates bounded connection-pool usage.
7. A metric reports permits in use and the wait time to acquire one.

## 16.3 The shape

```mermaid
sequenceDiagram
    autonumber
    participant R as Request (virtual thread)
    participant S as Semaphore (8 permits)
    participant A as Source A
    participant B as Source B
    participant H as Source H
    R->>S: acquire
    S-->>R: permit
    par eight subtasks
        R->>A: call (blocking)
    and
        R->>B: call (blocking)
    and
        R->>H: call (blocking)
    end
    A-->>R: result or timeout
    B-->>R: result
    H-->>R: result
    R->>S: release
    R->>R: synthesise available results
```

The semaphore sits *outside* the client. If you put it inside, you have already created the connection.

## 16.4 The orchestrator

```java
@Service
class ResearchOrchestrator {

    private final ChatClient chatClient;
    private final Semaphore permits;
    private final ResearchProperties props;
    private final MeterRegistry meters;

    ResearchOrchestrator(ChatModel model, ResearchProperties props, MeterRegistry meters) {
        this.chatClient = ChatClient.builder(model).build();
        this.props = props;
        this.meters = meters;
        this.permits = new Semaphore(props.maxConcurrentModelCalls());   // e.g. 8
        meters.gauge("ai.fanout.permits.in_use", permits,
                s -> props.maxConcurrentModelCalls() - s.availablePermits());
    }

    ResearchAnswer research(String question, List<Source> sources) {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

            Map<Source, StructuredTaskScope.Subtask<String>> tasks = new LinkedHashMap<>();

            for (Source source : sources) {
                tasks.put(source, scope.fork(() -> callSource(question, source)));
            }

            scope.joinUntil(Instant.now().plus(props.deadline()));   // 15 s
            scope.throwIfFailed(e -> new ResearchException("fan-out failed", e));

            Map<Source, String> results = tasks.entrySet().stream()
                    .filter(e -> e.getValue().state() == Subtask.State.SUCCESS)
                    .collect(Collectors.toMap(Map.Entry::getKey, e -> e.getValue().get()));

            return synthesise(question, results);
        } catch (TimeoutException e) {
            throw new ResearchException("research deadline exceeded", e);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new ResearchException("interrupted", e);
        }
    }

    private String callSource(String question, Source source) {
        permits.acquireUninterruptibly();
        try (var ignored = meters.timer("ai.fanout.source", "source", source.id()).start()) {
            return chatClient.prompt()
                    .system(source.systemPrompt())
                    .user(question)
                    .options(ChatOptions.builder().timeout(props.perCallTimeout()).build())
                    .call()
                    .content();
        } finally {
            permits.release();
        }
    }
}
```

:::note[Note 16.4.a — structured concurrency is still preview]
`StructuredTaskScope` has been a preview API through JDK 25 (JEP 505) and needs `--enable-preview`; the API has changed across previews, so check your JDK's JEP before copying this. The *discipline* it enforces — every subtask finishes or is cancelled before the method returns, and a failure propagates as one unit — is worth adopting now; if you cannot use a preview API, an `ExecutorService` with `invokeAll` and a timeout gives you 90% of it with more bookkeeping.
:::

## 16.5 Partial failure without a failed response

`ShutdownOnFailure` cancels everything when one task fails — right for a transaction, wrong for a research summary. Two changes make it tolerant:

```java
record SourceResult(Source source, String text, Throwable error) {}

SourceResult safeCall(String question, Source source) {
    try {
        return new SourceResult(source, callSource(question, source), null);
    } catch (RuntimeException e) {
        log.warn("source {} failed: {}", source.id(), e.toString());
        meters.counter("ai.fanout.source.error", "source", source.id()).increment();
        return new SourceResult(source, null, e);
    }
}
```

Then use `Joiner.awaitAllSuccessfulOrThrow()` only where you genuinely need all-or-nothing, and collect `SourceResult`s elsewhere. The synthesis prompt gets the sources it has, plus an explicit list of what was missing — the same honesty rule as project 4.2.

## 16.6 Why not a bigger thread pool

| Approach | Threads | What limits throughput | Behaviour under load |
| --- | --- | --- | --- |
| Sequential | 1 per request | Latency | Slow but stable |
| Fixed pool, 200 | 200 total | Pool size | Queue grows; timeouts at the client |
| Virtual threads, unbounded | ~1 per call | HTTP connection pool | `PoolAcquireTimeout` storms |
| Virtual threads + semaphore | ~1 per call, 8 in flight | Configured permits | Predictable; queue is visible |

The third row is the trap. Virtual threads make it *cheap* to have 5,000 calls in flight, and your HTTP client has 20 connections. The result is thousands of threads waiting on a connection with a 2-second acquire timeout: p99 explodes, error rates rise, and the CPU is idle the whole time.

:::warn[Common error 16.6.a — the semaphore sized by guesswork]
`maxConcurrentModelCalls` must be derived: provider requests-per-second × expected latency, capped by your HTTP client's connection pool and your own memory for buffers. Start at 8, measure permits-in-use and acquire-wait, and raise it only while p99 stays flat. Section 17 does the arithmetic.
:::

## 16.7 Observability for a fan-out

| Metric | Why |
| --- | --- |
| `ai.fanout.permits.in_use` | Are you saturated, or is the limit too low? |
| `ai.fanout.acquire.wait` | The hidden queue; a rising trend is your real latency |
| `ai.fanout.source.error{source}` | Which source is flaky, by name |
| `ai.fanout.duration` | Compare to the slowest single call |
| `ai.fanout.partial` | Answers produced with missing sources |

A fan-out that is 90% saturated at normal traffic has no headroom; the next spike is an incident.

## 16.8 What you get back

One research request, its wall-clock breakdown, and the two metrics that explain the numbers.

```http
POST /api/v1/research HTTP/1.1
Content-Type: application/json

{"question": "What changed in our competitive position in Q3?"}
```

```json
{
  "answer": "Three sources moved: filings show two competitors raised prices in August, hiring data shows a 40% increase in ML roles at Competitor A, and the news index picked up a partnership announcement on 12 Sep [financials, hiring, news]. Patent filings were unavailable.",
  "sources": [
    {"id": "financials", "ms": 4120, "tokens": 1840},
    {"id": "risks", "ms": 3980, "tokens": 1620},
    {"id": "competitors", "ms": 4402, "tokens": 2010},
    {"id": "filings", "ms": 4510, "tokens": 2104},
    {"id": "news", "ms": 3877, "tokens": 1490},
    {"id": "patents", "ms": 15000, "tokens": 0, "error": "deadline exceeded"}
  ],
  "missing": ["patents"],
  "timing": {"wallMs": 4521, "sequentialWouldBe": 30889},
  "permits": {"max": 8, "peakInUse": 8, "acquireWaitMs": 214}
}
```

Eight sources, four and a half seconds, against 30.9 s sequentially. The gap between `wallMs` and the slowest single source is 11 ms — that is what "actually parallel" looks like. If `wallMs` is close to the sum, your executor is not doing what you think.

The two metrics that decide whether to raise the limit:

```output
ai_fanout_permits_in_use         8.0        (max 8)   ← saturated
ai_fanout_acquire_wait_seconds   0.214      p95
ai_fanout_source_error_total{source="patents"}  37.0
ai_fanout_partial_total          61.0
```

Permits pinned at the maximum with a 214 ms acquire wait means the limit, not the provider, is now the latency. Raising it to 12 would cut `wallMs` by roughly 700 ms — and section 17 is where you check that the connection pool and the provider's concurrency cap allow it.

The same request with the whole fan-out exceeding its deadline — a clean failure, not a hung socket:

```json
{
  "error": "research deadline exceeded",
  "detail": "8 sources, 15s deadline, 5 completed, 3 cancelled",
  "partial": ["financials", "risks", "competitors", "filings", "news"],
  "timing": {"wallMs": 15004}
}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `ResearchOrchestrator` | question + 8 sources | `ResearchAnswer` | 4,521 ms |
| `StructuredTaskScope` | 8 forked subtasks | 7 results, 1 failed | deadline 15 s |
| `Semaphore` | 1 permit per call | blocks past 8 | peak 8/8 |
| `ChatClient` | source prompt | text + tokens | 1,490–2,104 |
| `Synthesise` | 5 result texts | final answer | 1 call |

:::note[Why `sequentialWouldBe` belongs in the response]
It is the only number that proves the fan-out is working, and it is free to compute — the sum of per-source latencies. When someone reports "it got slower", the difference between that field and `wallMs` tells you instantly whether parallelism broke or the model did.
:::



## 16.9 Definition of done

- [ ] Eight calls in parallel, measured total latency ≈ slowest call.
- [ ] Semaphore sized from config, derived in the ADR, with the reason.
- [ ] Partial results handled; missing sources named in the answer.
- [ ] Whole-fan-out deadline with cancellation.
- [ ] Permits-in-use and acquire-wait metrics.
- [ ] Load test at 20 concurrent requests, connection pool never exhausted.
- [ ] Preview-API usage documented, or replaced with `invokeAll`.

:::exercise[Exercise 16.1 · Grade the orchestrator]{id="scorecard" labels="True parallelism, measured,Semaphore at the scarce resource,Partial failure tolerated,Deadline and cancellation,Permits and queue metrics,Load test evidence,Pool sizing derived not guessed" scale="4"}
:::

Next: the arithmetic behind those permits, and the load test that proves it.
