---
section: "17"
title: "Project 5.2 — The capacity model, and the pool exhaustion drill"
kicker: "Track 5 · Virtual threads"
abstract: "Little's law, a connection pool, and a load test that breaks on purpose. The project where you produce the number in the config file instead of inheriting it from a blog post."
time: "26 min"
order: 17
outcomes:
  - "Derive concurrency limits from throughput and latency"
  - "Size a connection pool from the arithmetic, not from a default"
  - "Reproduce a connection-pool exhaustion incident deliberately"
  - "Read a load test for the signal that matters"
---

## 17.1 Brief

The fan-out service from project 5.1 is going live with a target of 40 research requests per second at p95 ≤ 8 s. Right now `maxConcurrentModelCalls` is 8 because 8 felt safe, and the HTTP client pool is the default 20.

Answer three questions with numbers: what should the semaphore be, what should the connection pool be, and what breaks first.

## 17.2 The only formula you need

Little's law, in the form you actually use:

$$
L = \lambda \times W
$$

where $$L$$ is the number of items in the system, $$\lambda$$ is arrival rate in requests per second, and $$W$$ is time in the system in seconds.

```text
Target: 40 req/s, 1.2 s average latency
L = 40 × 1.2 = 48 concurrent requests in flight
```

Forty-eight requests in flight means forty-eight virtual threads, which is nothing. The interesting number is how many of those are *inside a model call* at any instant.

```text
Per model call: 2.5 s service time
Concurrent model calls at 40 req/s, one call per request = 40 × 2.5 = 100
```

A hundred concurrent calls is your real requirement. Now compare it with what you have:

| Resource | Capacity | Max throughput at 2.5 s per call |
| --- | --- | --- |
| Semaphore permits | 8 | 8 / 2.5 = **3.2 calls/s** |
| HTTP connection pool | 20 | 20 / 2.5 = **8 calls/s** |
| Needed for the target | 100 | 40 calls/s |

The service is configured for 3.2 calls per second against a target of 40. It will not be slow — it will be *wrong*, with requests queueing for 12 seconds and clients timing out. That is the entire value of this exercise: the number was never checked.

## 17.3 Sizing the two pools

```text
permits    = ceil(λ × W_model) × safety
           = ceil(40 × 2.5) × 1.25
           = 125

connections = permits, if one call holds one connection
            = 125
```

Now the constraint that usually bites: the provider's rate limit.

| Provider limit | Value | Implication |
| --- | --- | --- |
| Requests per minute | 3,000 | 50/s — above the 40/s target, fine |
| Tokens per minute | 1,800,000 | 40/s × 1,500 tokens = 60,000/s = 3.6M/min — **over** |
| Concurrent requests | 64 | Caps permits at 64, not 125 |

The token limit, not the request limit, is the binding constraint. Either the prompt gets smaller or the throughput target comes down. This is the moment a capacity model pays for itself: you find out in a spreadsheet instead of in production.

```yaml
ai:
  fanout:
    max-concurrent-model-calls: 64        # provider's concurrent cap
    per-call-timeout: 6s
    deadline: 15s
  http:
    client:
      max-connections: 64
      max-connections-per-route: 64
      acquire-timeout: 2s
```

:::key[Two timeouts, two jobs]
`acquire-timeout` (2 s) is how long a call waits for a connection before failing fast. `per-call-timeout` (6 s) is how long the call itself may take. Setting the acquire timeout low is what turns an overload into a fast, measurable 503 instead of a 30-second hang that consumes a permit the whole time.
:::

## 17.4 The exhaustion drill

Reproduce the incident on purpose, in staging. It takes ten minutes and it is the most useful ten minutes in this track.

```java
@Test
void pool_exhaustion_produces_acquire_timeouts_not_slow_success() {
    // 200 concurrent requests, 20 connections, 500 ms service time, 200 ms acquire timeout
    var results = IntStream.range(0, 200)
            .mapToObj(i -> CompletableFuture.supplyAsync(
                    () -> client.get("/slow?ms=500"), virtualExecutor))
            .toList()
            .stream()
            .map(CompletableFuture::join)
            .toList();

    long failures = results.stream().filter(r -> r.status() == 503).count();

    assertThat(failures).as("requests failing on acquire timeout").isGreaterThan(0);
    assertThat(results).allSatisfy(r ->
            assertThat(r.elapsed()).isLessThan(Duration.ofMillis(900)));
}
```

What to look for, in order:

1. **CPU stays low while latency climbs.** That is the signature of a blocked-on-resource problem, not a compute problem. More threads will not help.
2. **`acquire-timeout` errors, not `timeout` errors.** The difference tells you whether you ran out of connections or of provider time.
3. **Permits in use pinned at the maximum, queue wait rising.** The semaphore is doing its job; the pool is too small.
4. **After the fix, latency drops but throughput does not rise.** Now the provider's rate limit is the ceiling, and the next move is batching or a cheaper model, not more concurrency.

:::warn[Common error 17.4.a — raising the pool to fix a queue]
If the provider allows 64 concurrent calls and your pool is 200, the extra 136 connections buy you nothing but more requests in the provider's queue, where you cannot see or cancel them. Size the pool to the *external* limit and let the semaphore hold the queue where you can measure it.
:::

## 17.5 Reading a load test

Run the drill at increasing concurrency and record four numbers per step. The shape below is what you should see; the knee is where the queue starts dominating.

:::chart[Illustrative · latency and error rate against concurrency]{type="line" x="concurrency" y="p95_ms" note="Illustrative shape: p95 stays flat until the pool saturates, then rises sharply"}
concurrency, p95_ms, errors_pct
10, 2600, 0
20, 2650, 0
40, 2700, 0
60, 2900, 0.1
80, 5200, 4.2
100, 12400, 18.6
:::

| Concurrency | p95 | Errors | Permits in use | Verdict |
| --- | --- | --- | --- | --- |
| 10 | 2.6 s | 0% | 10 | headroom |
| 40 | 2.7 s | 0% | 40 | headroom |
| 64 | 2.9 s | 0.1% | 64 | at the provider cap |
| 80 | 5.2 s | 4.2% | 64 | queueing, permits pinned |
| 100 | 12.4 s | 18.6% | 64 | failing |

The transition from 64 to 80 is the useful part: permits pinned at 64 and p95 nearly doubling means the queue is the bottleneck, and the correct response is to shed load (429 with a retry-after) rather than to add threads.

## 17.6 Load shedding as a feature

```java
if (!permits.tryAcquire(props.maxWait())) {
    meters.counter("ai.fanout.shed").increment();
    throw new ServiceBusyException("at capacity, retry after 2s");
}
```

A 429 in 200 ms is a better user experience than a 200 in 12 s, and it protects the requests already in flight. Pair it with `Retry-After` and a client that honours it.

## 17.7 What you get back

The load test summary, the config the arithmetic produced, and the error you get when it is wrong.

```bash
k6 run --vus 80 --duration 5m load/research.js
```

```output
     checks.........................: 95.8% ✓ 11496 ✗ 504
     http_req_duration..............: avg=2.61s min=1.9s med=2.4s max=12.4s p(95)=5.2s p(99)=9.8s
     http_req_failed................: 4.20% ✓ 504 ✗ 11496
     ai_fanout_permits_in_use.......: max=64
     ai_fanout_acquire_wait.........: p(95)=1.84s
     vus............................: 80   min=80   max=80
```

Four numbers from that run are the whole capacity story: 80 VUs in, permits pinned at 64, p95 at 5.2 s against a 2.5 s service time, and 4.2% failures. The queue is the latency.

The config the arithmetic produced, each line traceable to a number in the ADR:

```yaml
ai:
  fanout:
    max-concurrent-model-calls: 64        # provider concurrency cap, the binding limit
    per-call-timeout: 6s                  # p99 service time is 4.1s
    deadline: 15s                         # 3× p99
    shed-when-queue-exceeds: 64           # permits
  http:
    client:
      max-connections: 64                 # = permits
      acquire-timeout: 2s                 # fail fast, do not hold a permit
```

The error a caller gets when the service is at capacity — 200 ms, not 12 s:

```output
HTTP/1.1 429 Too Many Requests
Retry-After: 2

{"error":"at capacity","permitsInUse":64,"queueWaitMs":1840}
```

And the error you get when the pool is undersized, which is the incident this project exists to prevent — every request fails on *acquire*, not on the model:

```output
2026-11-26 09:41:12 WARN  o.a.h.i.c.PoolingHttpClientConnectionManager
  Timeout waiting for connection from pool
  uri=http://model-provider/v1/chat/completions acquireTimeout=2000ms
  active=20 idle=0 pending=176
```

`pending=176` is the queue, and it is invisible in your application metrics unless you export the pool's own numbers. That is why the drill asserts on *acquire* timeouts specifically.

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| k6 | 80 VUs | summary | p95 5.2 s |
| Tomcat / virtual threads | 80 concurrent | 80 threads | negligible |
| `Semaphore` | acquire requests | 64 permits | 176 waiting |
| HTTP pool | 64 permits' worth | 20 connections | 176 pending |
| `ServiceBusyException` | shed decision | 429 + `Retry-After` | 200 ms |

:::warn[The idle CPU is the tell]
In that incident CPU sits at 12% while p95 is 12 s. Every instinct says "scale out" — and adding instances does nothing, because the bottleneck is a per-instance connection pool talking to a provider that caps concurrency. Read the pool's `pending` count before you touch a replica count.
:::



## 17.8 Definition of done

- [ ] Little's law arithmetic in the ADR: λ, W, L, and the derived permits.
- [ ] Provider limits documented (requests, tokens, concurrency) with the binding one named.
- [ ] Semaphore and connection pool sized from that arithmetic, with a safety factor.
- [ ] Exhaustion drill test that asserts fast failures, not slow successes.
- [ ] Load test at four concurrency levels, results table checked in.
- [ ] Load shedding with `Retry-After` and a metric.
- [ ] Alert on `permits in use ≥ 90%` for five minutes.

:::exercise[Exercise 17.1 · Grade the capacity work]{id="checklist" items="Little's law applied and documented;Provider limits identified, binding one named;Permits derived, not guessed;Connection pool matches permits;Acquire timeout short and enforced;Exhaustion drill reproduces fast failures;Load test table at four levels;Load shedding with Retry-After"}
:::

Next: the migration. You have a service on a fixed thread pool that works, and a mandate to move it to virtual threads without an incident.
