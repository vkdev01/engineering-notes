---
section: "18"
title: "Project 5.3 — Migrating a thread-pool service without an incident"
kicker: "Track 5 · Virtual threads"
abstract: "A four-step migration with a rollback at every step: measure, replace the executor, find the pinning, fix the shared state, then remove the pool. Includes the six things that actually break."
time: "28 min"
order: 18
outcomes:
  - "Audit a service for virtual-thread hazards before switching"
  - "Replace a fixed pool with a virtual-thread executor safely"
  - "Find and fix pinning, thread-locals and pooling assumptions"
  - "Roll back at any step without a redeploy"
---

## 18.1 Brief

A document-processing service runs 40 tasks per request on a `ThreadPoolExecutor(16, 16, 200, queue)`. Under load the queue reaches 4,000 and latency is measured in minutes. It uses `ThreadLocal` for request context, `synchronized` for a cache, and an object pool for buffers.

Migrate it to virtual threads. The migration is not `Executors.newVirtualThreadPerTaskExecutor()` and a deploy — that version works in staging and then pins every carrier thread on the one `synchronized` block that happens to be hot.

## 18.2 Acceptance criteria

1. Throughput at 50 concurrent requests improves by ≥ 3× with p99 unchanged or better.
2. No carrier-thread pinning in steady state, verified with `-Djdk.tracePinnedThreads=full`.
3. Request context carried by `ScopedValue` (or an explicit parameter), not `ThreadLocal`.
4. The shared cache uses `ReentrantLock`, not `synchronized`.
5. Concurrency bounded by a semaphore, not by a pool size.
6. A feature flag switches between the old executor and virtual threads, at runtime.
7. A rollback runbook that takes under five minutes.

## 18.3 The four steps

```mermaid
flowchart LR
    M["1. Measure<br/>baseline throughput, p99, pinning"] --> E["2. Replace executor<br/>behind a flag"]
    E --> P["3. Find pinning<br/>tracePinnedThreads, JFR"]
    P --> F["4. Fix state<br/>ScopedValue, ReentrantLock, no pooling"]
    F --> V{"p99 within 10%?"}
    V -->|"yes"| D["Remove the old pool"]
    V -->|"no"| R["Flag off, investigate"]
```

Each step is independently shippable. That matters: a migration you cannot stop halfway is a migration you cannot ship on a Friday.

## 18.4 Step 1 — measure what you have

```java
// before: the pool is the limit, and the queue hides it
ThreadPoolExecutor pool = new ThreadPoolExecutor(
        16, 16, 200, TimeUnit.SECONDS,
        new LinkedBlockingQueue<>(4_000),
        new ThreadPoolExecutor.AbortPolicy());
```

Record three numbers before you change anything: throughput at 50 concurrent requests, p99 latency, and the queue depth over the run. Without a baseline you cannot claim an improvement, and you will not notice the regression.

## 18.5 Step 2 — replace the executor behind a flag

```java
@Configuration
class ExecutorConfig {

    @Bean
    ExecutorService taskExecutor(ConcurrencyProperties props) {
        return props.virtualThreads()
                ? Executors.newVirtualThreadPerTaskExecutor()
                : new ThreadPoolExecutor(16, 16, 200, TimeUnit.SECONDS,
                        new LinkedBlockingQueue<>(4_000), new AbortPolicy());
    }
}
```

```yaml
concurrency:
  virtual-threads: false     # flip to true, then to remove the pool entirely
  max-concurrent-tasks: 64
```

The bounded concurrency is *added* in the same commit, not later:

```java
@Service
class DocumentProcessor {

    private final Semaphore permits;
    private final ExecutorService executor;

    List<Result> process(List<Document> docs) {
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            return docs.stream()
                    .map(doc -> scope.fork(() -> {
                        permits.acquire();
                        try { return processOne(doc); }
                        finally { permits.release(); }
                    }))
                    .toList()
                    .stream()
                    .map(StructuredTaskScope.Subtask::get)
                    .toList();
        } catch (Exception e) {
            throw new ProcessingException(e);
        }
    }
}
```

:::warn[Common error 18.5.a — virtual threads without a bound]
`newVirtualThreadPerTaskExecutor()` has no queue and no limit. A request with 40 documents now creates 40 threads per request, 50 requests create 2,000, and each one opens a connection to the same database. You have replaced a bounded queue with an unbounded one, and the queue is now in Postgres.
:::

## 18.6 Step 3 — find the pinning

Two ways to pin a virtual thread to its carrier, and one of them is already fixed.

| Cause | Status | Fix |
| --- | --- | --- |
| `synchronized` block with a blocking call inside | Fixed in JDK 24 (JEP 491): virtual threads no longer pin on `synchronized` | Upgrade; on 21–23, replace with `ReentrantLock` |
| Native method or foreign function call | Still pins | Keep off the request path, or isolate in a platform thread |
| `Object.wait()` | Still pins | Replace with `Condition` |

```bash
# JDK 21–23
java -Djdk.tracePinnedThreads=full -jar app.jar

# JDK 24+
java -Djdk.tracePinnedThreads=full -XX:+UnlockDiagnosticVMOptions -jar app.jar

# or watch it in a JFR recording
jfr print --events jdk.VirtualThreadPinned recording.jfr
```

:::note[Note 18.6.a — upgrade first, then fix]
If you are on JDK 21 or 22, the largest pinning source is `synchronized`, and JDK 24 removed it. Moving to JDK 25 may fix most of your pinning without a single code change — which is a far cheaper migration than rewriting every `synchronized` block, and it is the order to attempt.
:::

## 18.7 Step 4 — the shared state

**ThreadLocal → ScopedValue.** A virtual thread per task means `ThreadLocal` values are per-task, which is usually what you want, but they are inherited inconsistently, they leak into pooled carrier threads, and they defeat the point of cheap threads when you hold large objects.

```java
// before
private static final ThreadLocal<RequestContext> CTX = new ThreadLocal<>();

// after — immutable, bounded lifetime, no leak
private static final ScopedValue<RequestContext> CTX = ScopedValue.newInstance();

ScopedValue.where(CTX, context).run(() -> process(docs));
```

`ScopedValue` is also a preview API on JDK 25 (JEP 506), so check your JDK. If you cannot use it, pass the context as a parameter — more typing, zero surprises, and the code gets easier to test.

**`synchronized` → `ReentrantLock`.** Only where a blocking call happens inside the critical section. A short `synchronized` block that touches a `HashMap` is fine and should be left alone.

```java
// before
synchronized (cache) {
    var hit = cache.get(key);
    if (hit == null) {
        hit = repository.load(key);      // blocking I/O inside the lock
        cache.put(key, hit);
    }
}

// after
lock.lock();
try {
    var hit = cache.get(key);
    if (hit == null) {
        hit = repository.load(key);
        cache.put(key, hit);
    }
} finally {
    lock.unlock();
}
```

**Object pools → no pools.** Buffer pools, connection pools sized "for 16 threads", and thread-affine caches all assume threads are expensive. With cheap threads, pooling usually adds contention: the pool's lock becomes the new bottleneck. Keep the pools that protect an external resource (database connections); drop the ones that only protected memory.

## 18.8 Before and after

| Property | Thread pool (16) | Virtual threads (bounded 64) |
| --- | --- | --- |
| Threads per request | Queued | One per task |
| Concurrency limit | Pool size | Semaphore, sized to the resource |
| Backpressure | Queue depth 4,000, invisible | `tryAcquire` + 429 |
| Pinning risk | N/A | `synchronized` (pre-24), native calls |
| Context propagation | `ThreadLocal` | `ScopedValue` or parameter |
| Debugging | Thread dump, 16 threads | Thread dump, thousands — use JFR |

:::tip[Thread dumps stop being useful]
With thousands of virtual threads, `jstack` output is unreadable. Use JFR events (`jdk.VirtualThreadStart`, `jdk.VirtualThreadEnd`, `jdk.VirtualThreadPinned`) and thread-dump only the carrier threads. Add this to the runbook before the migration, not during the first incident after it.
:::

## 18.9 The rollback

- Flag off → old executor → redeploy. Under five minutes, no data migration, no schema change.
- The semaphore stays in both paths, so the rollback does not reintroduce unbounded concurrency.
- Keep the old executor class for one release after the flag defaults to on, then delete it in a separate PR.

## 18.10 What you get back

The before/after benchmark, the pinning evidence, and the flag that reverses all of it.

```output
                          before (pool 16)   after (virtual, 64)   change
throughput @50 concurrent        38 req/s           121 req/s      3.2×
p50 latency                      4.1 s              1.3 s          3.2×
p99 latency                     41.0 s              1.9 s         21×
queue depth (peak)               4,000                64           bounded
heap after 10 min                1.9 GB             1.2 GB         −37%
```

The 21× improvement at p99 is the interesting column, not the 3.2× at p50. A bounded queue of 16 threads means a request can wait behind 4,000 others; a semaphore of 64 with load shedding means the worst case is a fast 429.

The pinning check, which is the step people skip:

```bash
java -Djdk.tracePinnedThreads=full -jar app.jar
```

```output
Thread[#412,ForkJoinPool-1-worker-3,5,CarrierThreads]
    java.base/java.lang.VirtualThread$VThreadContinuation.onPinned(VirtualThread.java:183)
    java.base/jdk.internal.misc.Unsafe.park(Unsafe.java:353)
    java.base/java.util.concurrent.locks.LockSupport.park(LockSupport.java:221)
    com.acme.docs.Cache.load(Cache.java:88)  <-- synchronized block, JDK 21
```

On JDK 21 that trace is a `synchronized` block around a repository call, and the fix is either `ReentrantLock` or an upgrade to 24+, where the same code no longer pins. On JDK 25 the same run should print nothing — and if it still prints, the cause is a native or foreign call, which no code change will fix.

The state migration, before and after, on the one class that held request context:

```java
// before
CTX.set(new RequestContext(tenantId, userId, traceId));
try { process(docs); } finally { CTX.remove(); }

// after
ScopedValue.where(CTX, new RequestContext(tenantId, userId, traceId))
           .run(() -> process(docs));
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `ExecutorService` | 40 tasks per request | 40 virtual threads | 64 permits |
| `Semaphore` | acquire per task | blocks past 64 | peak 64 |
| `ScopedValue` | context | readable in subtasks | `tenant=8c2f` |
| `ReentrantLock` | cache access | hit or load | 88 → 91% hit |
| JFR | runtime events | pinning events | 0 on JDK 25 |

The rollback, which is the reason the flag exists:

```yaml
concurrency:
  virtual-threads: false     # back to the 16-thread pool in under five minutes
  max-concurrent-tasks: 64   # the bound stays in both paths
```

:::note[Keep the bound in the rollback]
The single most common mistake in this migration is removing the semaphore when you revert, "because the pool bounds it now". It does not: the pool bounds *threads*, and the connection pool is what actually runs out. Keep the permit check in both paths and the rollback is genuinely safe.
:::



## 18.11 Definition of done

- [ ] Baseline throughput and p99 recorded before any change.
- [ ] Feature flag switching executor at runtime.
- [ ] Semaphore bound added in the same commit as virtual threads.
- [ ] Pinning checked with `tracePinnedThreads` and JFR, with the output in the PR.
- [ ] `ThreadLocal` audit complete: each one either migrated or justified.
- [ ] `synchronized` blocks containing blocking calls replaced.
- [ ] Rollback runbook, timed.
- [ ] JFR-based debugging notes added to the ops runbook.

:::exercise[Exercise 18.1 · Grade the migration]{id="scorecard" labels="Baseline measured first,Flag with runtime rollback,Bound added with virtual threads,Pinning audited with evidence,ThreadLocal audit complete,Object pools reviewed,Rollback under five minutes" scale="4"}
:::

That closes the five tracks. Next: one system that uses all of them, and the standards reference you will keep coming back to.
