---
section: "9"
title: "Project 2.3 — An evaluation harness you trust"
kicker: "Track 2 · LangChain4j"
abstract: "Retrieval metrics computed in code, generation judged against a rubric, and a CI gate with thresholds. The project that turns 'it feels better' into a number a reviewer can argue with."
time: "30 min"
order: 9
outcomes:
  - "Compute recall@k, MRR and nDCG from a labelled set"
  - "Judge generation quality with a pinned rubric and a pinned model"
  - "Handle judge non-determinism without flaky builds"
  - "Set thresholds that gate a merge"
---

## 9.1 Brief

Three people changed the chunking, the prompt and the embedding model last month. Nobody can say which change helped. Build the harness that answers it, and make it run on every pull request that touches retrieval or prompts.

There are two different measurements and they must not be mixed:

- **Retrieval quality** — deterministic, cheap, computed from labels. Recall, MRR, nDCG.
- **Generation quality** — judged, expensive, noisy. Faithfulness, relevance, refusal correctness.

Mixing them produces a single score that hides which half broke.

## 9.2 Acceptance criteria

1. A JSONL dataset of ≥ 100 cases, each with question, expected doc ids, and an optional reference answer.
2. `recallAtK`, `mrr`, `ndcgAtK` computed in plain Java, unit-tested against hand-computed values.
3. Generation scored by a judge model with a fixed rubric, at temperature 0, repeated 3 times with the median taken.
4. Judge prompt and judge model version pinned in the repository, with a hash recorded in the report.
5. Thresholds: recall@5 ≥ 0.85, faithfulness ≥ 0.90, refusal correctness ≥ 0.95.
6. The run writes `target/eval-report.json` with per-case scores and aggregate metrics.
7. A regression beyond tolerance fails the build with the failing cases named.

## 9.3 The dataset

`src/test/resources/eval/catalogue.jsonl`:

```json
{"id":"q001","question":"Does the A4 bracket fit the 2026 rail?","expectedDocs":["doc-rail-2026"],"reference":"Yes, the A4 bracket fits all 2026 rails."}
{"id":"q002","question":"What is the return window for special orders?","expectedDocs":["doc-returns-special"],"reference":"14 days, and the item must be unopened."}
{"id":"q003","question":"How many SKU-8841 are in stock in Pune?","expectedDocs":[],"reference":"live","kind":"tool"}
```

:::tip[Where the cases come from]
Forty from the support queue with the page the human actually used, thirty from the product team's own questions, thirty adversarial ones you write yourself: a question about a product that does not exist, a question in another language, a question that mixes two products, a question that tries to extract a discount. The adversarial third is where the real failures live.
:::

## 9.4 Retrieval metrics, in code

```java
record RetrievalScore(double recallAt5, double mrr, double ndcgAt10) {}

static RetrievalScore score(List<String> retrieved, Set<String> expected, int k) {
    if (expected.isEmpty()) return new RetrievalScore(1, 1, 1);   // tool cases excluded

    var topK = retrieved.stream().limit(k).toList();
    long hits = topK.stream().filter(expected::contains).count();
    double recall = hits / (double) expected.size();

    double mrr = 0;
    for (int i = 0; i < topK.size(); i++) {
        if (expected.contains(topK.get(i))) { mrr = 1.0 / (i + 1); break; }
    }

    double dcg = 0;
    for (int i = 0; i < Math.min(10, retrieved.size()); i++) {
        if (expected.contains(retrieved.get(i))) dcg += 1.0 / (Math.log(i + 2) / Math.log(2));
    }
    double idcg = 0;
    for (int i = 0; i < Math.min(10, expected.size()); i++) {
        idcg += 1.0 / (Math.log(i + 2) / Math.log(2));
    }
    return new RetrievalScore(recall, mrr, idcg == 0 ? 0 : dcg / idcg);
}
```

```java
@Test
void metrics_match_hand_computed_values() {
    var expected = Set.of("doc-b");
    assertEquals(1.0 / 3, score(List.of("doc-a", "doc-c", "doc-b"), expected, 5).mrr(), 1e-9);
    assertEquals(0.0, score(List.of("doc-a"), expected, 5).recallAt5(), 1e-9);
    assertEquals(1.0, score(List.of("doc-b"), expected, 5).recallAt5(), 1e-9);
}
```

:::warn[Common error 9.4.a — a metric without a unit test]
Every retrieval metric is three lines of arithmetic and every implementation of nDCG gets the discount wrong the first time. Hand-compute two cases and assert them. Otherwise you will tune against a broken ruler for a month.
:::

## 9.5 Judging generation

```java
static final String JUDGE_RUBRIC = """
        You grade an answer against a reference and its sources.
        Return JSON: {"faithfulness":0-1,"relevance":0-1,"verdict":"pass|fail","why":"<=20 words"}

        faithfulness: every claim in the answer is supported by the sources.
        relevance:    the answer addresses the question asked.
        verdict:      fail if any claim is unsupported, even if it is true.

        Question: {{question}}
        Sources: {{sources}}
        Answer: {{answer}}
        Reference: {{reference}}
        """;
```

```java
double judge(String question, String sources, String answer, String reference) {
    var replies = IntStream.range(0, 3)
            .mapToObj(i -> judgeModel.chat(render(JUDGE_RUBRIC, question, sources, answer, reference)))
            .map(Json::parseScore)
            .sorted()
            .toList();
    return replies.get(1);   // median of three
}
```

Three runs, median, temperature 0. Not because it makes the judge correct, but because it makes the judge *stable enough* that a two-point drop is signal rather than noise.

:::note[Note 9.5.a — pin the judge]
Record `judgeModel` and a hash of the rubric in every report. If the provider updates the judge model, your absolute scores move and every historical comparison becomes invalid. When that happens you re-baseline deliberately — you do not discover it during an incident review.
:::

## 9.6 What the numbers look like

The shape below is what you should expect as `topK` grows: recall rises and then flattens, while latency keeps climbing and context cost climbs with it. The knee is your `topK`. The numbers are illustrative — your corpus decides them.

:::chart[Illustrative shape · recall@k and latency by topK]{type="line" x="topK" y="recall" yfmt="pct" note="Illustrative: the knee, not measurements from a specific corpus"}
topK, recall, p95_ms
5, 0.78, 60
10, 0.86, 75
20, 0.91, 95
40, 0.93, 140
80, 0.94, 230
:::

| Metric | Baseline | After chunking change | Verdict |
| --- | --- | --- | --- |
| recall@5 | 0.78 | 0.86 | ship |
| MRR | 0.61 | 0.72 | ship |
| faithfulness | 0.91 | 0.90 | within tolerance |
| p95 latency | 1.24 s | 1.31 s | acceptable |
| cost per answer | ₹0.42 | ₹0.47 | needs a note in the PR |

## 9.7 Wiring it into CI

```yaml
name: eval
on:
  pull_request:
    paths:
      - "src/main/resources/prompts/**"
      - "src/main/java/**/retrieval/**"
      - "src/test/resources/eval/**"
jobs:
  evaluate:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: pgvector/pgvector:pg17
        env: { POSTGRES_PASSWORD: test }
        ports: ["5432:5432"]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { java-version: "25", distribution: temurin, cache: maven }
      - run: mvn -B -Dgroups=eval verify
      - uses: actions/upload-artifact@v4
        if: always()
        with: { name: eval-report, path: target/eval-report.json }
```

:::warn[Common error 9.7.a — running eval on every commit]
An eval suite of 100 cases with three judge runs each is 300 model calls. On every push, that is a budget problem and a flaky-build problem. Gate on paths, run the full suite nightly, and keep a 20-case smoke subset for every push.
:::

## 9.8 What you get back

The report file, the console line that gates the merge, and the per-case detail that makes a failure actionable.

```json
{
  "runAt": "2026-11-26T02:14:09Z",
  "dataset": "catalogue-120.jsonl",
  "judgeModel": "gpt-5-mini",
  "rubricHash": "b41c9d2e",
  "retrieval": {
    "recallAt5": 0.862,
    "recallAt20": 0.913,
    "mrr": 0.724,
    "ndcgAt10": 0.831
  },
  "generation": {
    "faithfulness": 0.905,
    "relevance": 0.931,
    "refusalCorrectness": 0.967,
    "judgedCases": 120,
    "judgeRuns": 3
  },
  "thresholds": {"recallAt5": 0.85, "faithfulness": 0.90, "refusalCorrectness": 0.95},
  "verdict": "pass",
  "cost": {"modelCalls": 486, "inputTokens": 812440, "outputTokens": 96120}
}
```

The line that appears in the build log when it fails:

```output
[ERROR] EvalGateTest.catalogue_thresholds:38
        recall@5 = 0.798 (threshold 0.85, baseline 0.862)
        6 failing cases:
          q014  expected doc-rail-2026, got doc-rail-2025   (score 0.61)
          q041  expected doc-returns-special, got doc-returns-standard
          q067  expected doc-warranty-eu, got (no hit above 0.55)
          q089  expected doc-rail-2026, got doc-mounting-kit
          q102  expected doc-warranty-eu, got doc-warranty-global
          q118  expected doc-returns-special, got (no hit above 0.55)
```

Those six cases are the finding. Three of them are the same failure — a document that was split at a table boundary — and one commit fixes all three. Without per-case output you would know only that a number moved.

What the judge actually returns for one case, so you can audit the grader rather than trust it:

```json
{
  "case": "q002",
  "question": "What is the return window for special orders?",
  "answer": "14 days, and the item must be unopened. [1]",
  "reference": "14 days, and the item must be unopened.",
  "scores": [0.95, 0.90, 0.95],
  "median": 0.95,
  "verdict": "pass",
  "why": "Both claims appear verbatim in source [1]."
}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `EvalRunner` | 120 cases | per-case results | 120 rows |
| `Retriever` | question | ranked doc ids | 20 per case |
| `Metrics` | ranked ids + expected | `RetrievalScore` | `recall@5=0.862` |
| `Judge` | question, sources, answer | 3 scores | median 0.95 |
| `EvalGate` | metrics + thresholds | pass or fail | `pass` |

:::note[Why the median, not the mean]
Three judge runs per case, median per case, then the aggregate. A mean lets one 0.1 outlier drag a 0.95 case to 0.68 and fail the build for no reason; the median is stable at the cost of one extra call. Cheap insurance against a flaky gate — and a flaky gate gets switched off within a month.
:::



## 9.9 Definition of done

- [ ] Dataset ≥ 100 cases, a third adversarial, stored as JSONL in the repo.
- [ ] Retrieval metrics unit-tested against hand-computed values.
- [ ] Judge rubric and model pinned, hash recorded in the report.
- [ ] Median of three for judged scores.
- [ ] `eval-report.json` with per-case detail so a failure names its cases.
- [ ] CI gate on prompt and retrieval paths, nightly full run.
- [ ] Thresholds documented in the ADR, with the reason for each number.

:::exercise[Exercise 09.1 · Grade the harness]{id="checklist" items="Dataset with adversarial cases;Retrieval metrics unit-tested;Judge rubric pinned and versioned;Median of three judge runs;Per-case report artifact;CI gate on prompt paths;Thresholds justified in an ADR"}
:::

That is track 2. Track 3 goes below the assistant and into the retrieval substrate, where most RAG failures actually live.
