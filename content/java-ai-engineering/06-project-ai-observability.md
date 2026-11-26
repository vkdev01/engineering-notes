---
section: "6"
title: "Project 1.4 — Cost, latency and a gate that holds"
kicker: "Track 1 · Spring AI"
abstract: "The assistant works. Now make it operable: a per-request token budget, a cache that respects tenancy, metrics that answer 'what did this cost', a circuit breaker that opens before the invoice does, and an evaluation gate in CI."
time: "26 min"
order: 6
outcomes:
  - "Instrument every model call with tokens, latency and outcome"
  - "Enforce a token budget in code, before the request leaves"
  - "Add a cache without leaking one tenant's answer to another"
  - "Put an evaluation gate in the pipeline"
---

## 6.1 Brief

Finance asks what the assistant costs per conversation. Support asks why it was slow on Tuesday. Engineering asks whether last night's prompt change made answers worse. Right now the honest answer to all three is "we do not know".

This project adds nothing to the product's features and everything to its viability. It is the project that most portfolio repositories skip, and the one that gets you taken seriously in a review.

## 6.2 Acceptance criteria

1. Every model call records: model, prompt tokens, completion tokens, latency, outcome, tenant, feature.
2. A request whose estimated prompt exceeds the budget is rejected with `413` before the provider is called.
3. A response cache keyed by `(tenant, model, prompt hash, temperature)`; no cross-tenant hit is possible.
4. The model client has a circuit breaker: open after 20 failures in 30 s, half-open after 15 s.
5. `/actuator/prometheus` exposes `gen_ai_client_token_usage_total` by `gen_ai_request_model` and `gen_ai_token_type`.
6. A dashboard answers: cost per conversation, p95 latency by feature, refusal rate, fallback rate.
7. The evaluation gate runs on every PR touching prompts or retrieval; a drop in the score blocks the merge.

## 6.3 What to measure

```mermaid
flowchart LR
    REQ["Request"] --> BUD["Budget check<br/>est. tokens > max → 413"]
    BUD --> CACHE{"Cache hit?"}
    CACHE -->|"yes"| RET["Return + cache_hit metric"]
    CACHE -->|"no"| CB{"Circuit open?"}
    CB -->|"yes"| DEG["Degrade: cached or refusal"]
    CB -->|"no"| LLM["Model call<br/>span + token counts"]
    LLM --> REC["Record usage row<br/>tenant, feature, cost"]
    REC --> RES["Response"]
```

| Metric | Type | Why it exists |
| --- | --- | --- |
| `gen_ai.client.token.usage` | counter, by model + type | Cost, and the input to the budget |
| `ai.request.duration` | timer, by feature | SLO compliance and regression detection |
| `ai.guardrail.refusal` | counter | Is the assistant useless, or is the corpus thin? |
| `ai.cache.hit_ratio` | gauge | Whether the cache earns its complexity |
| `ai.fallback.total` | counter | Early warning of provider trouble |
| `ai.tool.error` | counter, by tool | A broken tool looks like a dumb model |

:::key[One span per model call]
Use the OpenTelemetry GenAI semantic conventions: span name `chat {model}`, attributes `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`. Spring Boot 4.2 ships opt-in support for these conventions, so you get the attribute names right without inventing your own vocabulary.
:::

## 6.4 The budget

```java
@Component
class TokenBudget {

    private final JTokkitTokenCountEstimator estimator;   // same measure compaction uses
    private final BudgetProperties props;

    void checkBeforeCall(String systemPrompt, String userPrompt, int maxOutputTokens) {
        int input = estimator.estimate(systemPrompt) + estimator.estimate(userPrompt);
        int total = input + maxOutputTokens;
        if (total > props.maxTotalTokens()) {
            throw new BudgetExceededException(total, props.maxTotalTokens());
        }
    }
}
```

```yaml
ai:
  budget:
    max-total-tokens: 12000     # one request, including output reservation
    max-output-tokens: 1200
    per-tenant-daily-tokens: 2000000
```

The daily per-tenant cap is the one that saves you from a retry loop. A single misbehaving client can burn a month of budget in an hour; the cap turns that into a 429 and an alert.

:::warn[Common error 6.4.a — counting after the fact]
Recording tokens after the response arrives is necessary but not sufficient. The budget must be checked *before* the call, using the same estimator the session uses for compaction, or your numbers and your guardrail disagree by 20% and neither is trusted.
:::

## 6.5 The cache

```java
record CacheKey(UUID tenantId, String model, String promptHash, double temperature) {}

@Component
class AnswerCache {

    private final Cache<CacheKey, CachedAnswer> cache;   // Caffeine, 10 min, 10k entries

    Optional<CachedAnswer> get(CacheKey key) {
        return Optional.ofNullable(cache.getIfPresent(key));
    }

    void put(CacheKey key, CachedAnswer answer) {
        cache.put(key, answer);
    }

    static CacheKey of(UUID tenant, String model, String prompt, double temperature) {
        return new CacheKey(tenant, model, sha256(prompt), temperature);
    }
}
```

Cache only the deterministic layer: classification, extraction, summarisation of an unchanged document. Never cache a conversational turn whose answer depends on session state, and never key a cache on prompt text alone — the tenant is part of the identity of the answer.

| Cacheable | Not cacheable |
| --- | --- |
| Ticket triage (project 1.1) | Chat with session memory |
| Document summary by `content_hash` | Anything with a tool call in it |
| Embeddings | Answers containing personal data |

## 6.6 The breaker and the timeout

```java
@Bean
ChatClient resilientChatClient(ChatModel model) {
    var breaker = CircuitBreaker.of("llm", CircuitBreakerConfig.custom()
            .slidingWindowSize(30)
            .failureRateThreshold(50)
            .waitDurationInOpenState(Duration.ofSeconds(15))
            .build());

    return ChatClient.builder(new ResilientChatModel(model, breaker))
            .defaultOptions(ChatOptions.builder().timeout(Duration.ofSeconds(20)).build())
            .build();
}
```

Three numbers, each with a reason: a 20 s timeout because a 1,200-token answer rarely needs more and a hung socket should not hold a virtual thread for a minute; a 30-call window so one slow minute opens the breaker; a 15 s half-open probe so recovery is automatic.

## 6.7 The evaluation gate

```java
@Tag("eval")
class PromptRegressionTest {

    record Case(String input, String expectedCategory, String expectedSeverity) {}

    @Test
    void triage_accuracy_does_not_regress() {
        var cases = EvalSets.load("triage-120.jsonl");     // 120 labelled tickets
        var service = context.getBean(TriageService.class);

        long correct = cases.stream()
                .filter(c -> {
                    var r = service.triage(new Ticket(UUID.randomUUID(), c.input(), c.input()));
                    return r.category().name().equals(c.expectedCategory());
                })
                .count();

        double accuracy = correct / (double) cases.size();
        assertThat(accuracy).as("triage accuracy").isGreaterThanOrEqualTo(0.88);
    }
}
```

Tag it `eval`, run it in a nightly job and on every PR that touches `prompts/`, `TriagePolicy` or the retrieval config. A prompt is code; treat a change to it like a change to a `switch` statement.

:::tip[Record the model version in the result]
Store the model name and a hash of the prompt in every eval run. When accuracy drops six weeks later, the diff between two runs tells you whether it was your change or the provider's model update — and providers do update models in place.
:::

## 6.8 The cost model

Do the arithmetic before the invoice. For one feature:

| Line | Value | Note |
| --- | --- | --- |
| Requests per day | 6,000 | one triage per ticket |
| Input tokens per request | 900 | system 350 + ticket 550 |
| Output tokens per request | 120 | JSON object |
| Monthly input tokens | 162M | 6,000 × 900 × 30 |
| Monthly output tokens | 21.6M | 6,000 × 120 × 30 |
| Cache hit rate | 35% | duplicate tickets and re-runs |
| Effective monthly calls | 105M input / 14M output | after cache |

Put your provider's per-million prices into those two rows and you have a number you can defend in a budget meeting. The cache hit rate is the line people forget; on a support queue it is usually the cheapest win available.

## 6.9 What you get back

The three artefacts this project produces: a metrics endpoint, a usage row, and an eval report.

```http
GET /actuator/prometheus HTTP/1.1
```

```output
# HELP gen_ai_client_token_usage_total Tokens consumed by model calls
gen_ai_client_token_usage_total{gen_ai_request_model="gpt-5-mini",gen_ai_token_type="input"} 1.4820446E7
gen_ai_client_token_usage_total{gen_ai_request_model="gpt-5-mini",gen_ai_token_type="output"} 1.923110E6

ai_request_duration_seconds_bucket{feature="triage",le="0.5"} 4120
ai_request_duration_seconds_bucket{feature="triage",le="2.0"} 5988
ai_cache_hit_ratio{feature="triage"} 0.35
ai_guardrail_refusal_total{feature="docs_qa"} 214.0
ai_fallback_total{outcome="fallback"} 187.0
```

One usage row per call, which is what the cost report is built from:

```sql
SELECT feature, model, sum(input_tokens) AS tin, sum(output_tokens) AS tout, count(*) AS calls
FROM model_usage WHERE at >= now() - interval '1 day' GROUP BY 1, 2;
```

```output
 feature  | model      |    tin     |   tout  | calls
----------+------------+------------+---------+-------
 triage   | gpt-5-mini | 5,391,600  | 698,400 |  5,988
 docs_qa  | gpt-5-mini | 9,428,846  | 1,224,710 | 4,402
```

At ₹18 per million input and ₹72 per million output, that day cost ₹97 + ₹50 + ₹170 + ₹88 — the arithmetic you can defend in a budget meeting, from one query.

The eval report a reviewer reads in the PR:

```json
{
  "runAt": "2026-11-25T02:10:44Z",
  "judgeModel": "gpt-5-mini",
  "rubricHash": "b41c9d2e",
  "cases": 120,
  "metrics": {"accuracy": 0.908, "refusalCorrectness": 0.967, "faithfulness": 0.912},
  "thresholds": {"accuracy": 0.88, "refusalCorrectness": 0.95, "faithfulness": 0.90},
  "verdict": "pass",
  "regressions": []
}
```

And the same report when a prompt change made things worse — this is the output that blocks a merge:

```json
{
  "cases": 120,
  "metrics": {"accuracy": 0.841, "refusalCorrectness": 0.958, "faithfulness": 0.887},
  "verdict": "fail",
  "regressions": [
    {"id": "t-0042", "expected": "INTEGRATION", "got": "BUG", "input": "webhook signature rejects every payload"},
    {"id": "t-0077", "expected": "DATA_EXPORT", "got": "OTHER", "input": "bulk export to S3 keeps timing out"}
  ]
}
```

:::tip[Store the two numbers that explain the third]
Model name and prompt hash per run. When accuracy drops six weeks later, the report tells you whether you changed something or the provider did — and providers do update models in place, without a version bump you can see.
:::



## 6.10 Definition of done

- [ ] Token counts recorded per call, by model and type, in the metrics registry.
- [ ] Budget enforced before the call with the same estimator used for compaction.
- [ ] Per-tenant daily cap with a 429 and an alert.
- [ ] Cache keyed with tenant and model; a test proves no cross-tenant hit.
- [ ] Circuit breaker with documented thresholds.
- [ ] Eval suite of ≥ 100 labelled cases, gating PRs that touch prompts.
- [ ] A one-page cost model checked into `docs/`.

:::exercise[Exercise 06.1 · Grade the operability]{id="scorecard" labels="Per-call token metrics,Pre-call budget enforcement,Per-tenant daily cap,Tenant-safe cache,Circuit breaker with reasons,Evaluation gate in CI,Cost model documented" scale="4"}
:::

:::qa[Is a 35% cache hit rate realistic?]
On a support queue, yes — duplicates, retries and re-runs are a large share of traffic. On a conversational assistant, close to zero. Measure before you build the cache; the complexity is only worth it where the measured hit rate is above about 15%.
:::

That closes track 1. Track 2 rebuilds the same three features as typed interfaces, which is the shape you want when the AI code has to live in a library.
