---
section: "19"
title: "Capstone — a support copilot a company would actually run"
kicker: "Capstone"
abstract: "All five tracks in one system: retrieval over the docs corpus, tools over the ticket and order services, MCP for the tools, virtual threads for the fan-out, and a gateway for authorisation. Six phases, each shippable."
time: "35 min"
order: 19
outcomes:
  - "Compose the five tracks into one deployable system"
  - "Sequence the build so every phase ships something"
  - "Define SLOs, cost and security controls for the whole"
  - "Write the runbook before the incident"
---

## 19.1 The system

A support copilot for 400 agents. An agent opens a ticket and asks a question. The copilot retrieves from documentation, reads the ticket and the customer's orders, and answers with citations and a proposed next action. Every write is approved by the agent.

```mermaid
flowchart TB
    subgraph Edge["Edge"]
        UI["Agent console"] --> GW["API gateway<br/>OAuth2 · rate limit"]
    end
    subgraph Copilot["Copilot service (Spring Boot 4.2)"]
        CTL["Chat controller (SSE)"]
        ORCH["Orchestrator<br/>virtual threads · semaphore"]
        RAG["Retrieval advisor"]
        AGT["Tool agent<br/>session memory · approval"]
        GUA["Guardrails<br/>budget · redaction"]
    end
    subgraph Data["Data"]
        PG[("pgvector<br/>docs chunks")]
        TDB[("tickets")]
    end
    subgraph MCPs["MCP servers (owned by other teams)"]
        OM["orders-mcp"]
        BM["billing-mcp"]
        DM["deploys-mcp"]
    end
    subgraph Obs["Observability"]
        OT["OTel collector"]
        PM["Prometheus"]
    end
    CTL --> ORCH --> RAG --> PG
    ORCH --> AGT --> GUA
    AGT -->|"MCP client"| OM
    AGT -->|"MCP client"| BM
    AGT -->|"MCP client"| DM
    AGT --> TDB
    ORCH -.-> OT
    Copilot -.-> PM
```

Every box in that diagram is a project you have already built. The capstone is not new code; it is the integration decisions — where the transaction boundary is, who owns the retry, and what the user sees when a dependency is down.

## 19.2 The phases

| Phase | Ships | Track used | Done when |
| --- | --- | --- | --- |
| 1 | Docs Q&A with citations, read-only | 1, 3 | recall@5 ≥ 0.85 on 100 real questions |
| 2 | Ticket context in the answer | 1, 4 | answer cites the ticket and the doc |
| 3 | Read tools over MCP (orders, billing) | 4 | three servers merged, degraded mode tested |
| 4 | Write tools with approval | 1, 4, 5 | no write without an approval token |
| 5 | Fan-out for multi-source questions | 5 | p95 ≤ 8 s at 40 req/s |
| 6 | Cost, eval gate, runbook | 1, 3 | cost per conversation known; eval blocks bad prompts |

Phase 1 is deliberately the most boring and the most valuable. If retrieval is bad, nothing above it matters.

## 19.3 Acceptance criteria for the whole

1. An answer with a citation for every factual claim, or an explicit "not in the documentation".
2. p95 ≤ 8 s at 40 req/s sustained for 30 minutes; p99 ≤ 15 s.
3. Zero writes without an approval token bound to the exact arguments.
4. Cross-tenant retrieval impossible: RLS plus a test.
5. Cost per conversation ≤ a stated budget, enforced per tenant per day.
6. Degraded mode: with any one MCP server down, the copilot answers and names the missing system.
7. Every model call traced with `gen_ai.*` attributes; every tool call audited.
8. Rollback of any phase by config flag, not by revert.

## 19.4 The integration decisions

Four decisions that only appear when you compose the projects, and each has one defensible answer:

- **One retry owner.** The HTTP client retries transport failures; the orchestrator retries validation failures; nothing else retries. Three layers of retry multiply into eight attempts and a 30-second tail.
- **One budget owner.** The token budget is checked in the orchestrator before fan-out, and the fan-out divides it among sources. Per-source budgets that each think they have the full window will overflow it.
- **One identity.** The caller's token flows to every MCP call. There is no service account with broad access anywhere in the path.
- **One session.** The session id is per conversation, tenant-scoped, and written before the first model call — so a crash mid-turn leaves a resumable state rather than an orphan.

:::warn[Common error 19.4.a — the composed timeout]
Each layer has a timeout: 6 s per model call, 15 s for the fan-out, 20 s at the HTTP client, 30 s at the gateway. The user's browser gives up at 25 s. The effective timeout is the *smallest* one on the path, and the layer that times out first is the one that decides what the user sees. Write the chain down and check the ordering.
:::

## 19.5 SLOs and what to alert on

| SLO | Target | Alert |
| --- | --- | --- |
| Availability | 99.5% monthly | 5xx rate > 1% for 5 min |
| Latency | p95 ≤ 8 s | p95 > 8 s for 10 min |
| Groundedness | ≥ 95% of answers cite a source | weekly eval drop > 5 points |
| Cost | ≤ budget per conversation | daily spend > 120% of forecast |
| Safety | 0 writes without approval | any occurrence — page immediately |

Alert on the *user-visible* symptom, not on the cause. "p95 latency above target" is an alert; "permits in use above 90%" is a dashboard panel that explains it.

## 19.6 The runbook

Write this before launch. It is four pages and it is the difference between an incident and an outage.

```markdown
## Copilot runbook

### Answers are wrong / uncited
1. Check eval dashboard: retrieval recall or generation faithfulness?
2. Retrieval → check `max(embedded_at)`, active embedding version, index plan.
3. Generation → check prompt version deployed, model version reported by provider.
4. Roll back: flip `copilot.prompt-version` to the previous value.

### Latency above 8 s
1. `ai.fanout.permits.in_use` at max? → provider or pool saturated.
2. `ai.fanout.acquire.wait` rising? → connection pool too small for the load.
3. Provider 429s? → load shed: `copilot.shed.enabled=true`, raise Retry-After.

### An MCP server is down
1. Confirm: `/actuator/health` per connection, or the audit log gap.
2. Nothing to do — tools are excluded for 5 min and the answer names the gap.
3. If it lasts, disable the connection to stop the health-check noise.

### Suspected prompt injection
1. Query the audit log by tenant and time window; look for write tools.
2. No write executes without approval — verify the approval was not given.
3. Rotate the caller's token; keep the audit rows.
```

## 19.7 Cost model for the whole

| Line | Per conversation |
| --- | --- |
| Retrieval embedding | 1 small call |
| Fan-out (3 sources, 2 rounds) | 6 model calls |
| Synthesis | 1 model call, 1,500 output tokens |
| Tools | 2–4 MCP calls, no model cost |
| Cache hit rate 20% | −20% on the model lines |

Multiply by conversations per day and you have the monthly number. Put it in the ADR next to the budget, and reconcile monthly — the difference is always either a prompt that grew or a fan-out that got wider.

## 19.8 What you get back

One conversation with the copilot, start to finish — citations, a tool call, an approval, and the numbers behind the turn.

```http
POST /copilot/chat HTTP/1.1
Accept: text/event-stream
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{"sessionId": "conv-91a4", "message": "Customer says the October invoice is wrong and their export is failing. What do I tell them?"}
```

```output
event: token
data: Two separate things here.

event: tool_call
data: {"tool":"orders__getOrder","args":{"orderId":"ORD-88213"}}
event: tool_call
data: {"tool":"billing__getInvoice","args":{"invoiceId":"INV-2291"}}
event: tool_result
data: {"tool":"orders__getOrder","status":"ok","ms":62}
event: tool_result
data: {"tool":"billing__getInvoice","status":"ok","ms":74}

event: token
data: 1) The invoice is correct in amount (₹1,499) but was charged twice —
event: token
data: two charge ids on 18 Oct [billing]. 2) The export failure is ERR_4417,
event: token
data: a stale lock held by a worker from the 02:10 deploy [docs].

event: tool_call
data: {"tool":"billing__refund","args":{"invoiceId":"INV-2291","amount":1499.00},"state":"pending_approval","approvalToken":"apr-3d81…"}

event: done
data: [DONE]
```

What the agent sees rendered — the answer, the sources, and the proposed action:

```json
{
  "answer": "The invoice amount is correct but was charged twice (two charge ids, 18 Oct). The export failure is ERR_4417 — a stale lock from the 02:10 deploy. I suggest refunding one charge and clearing the lock.",
  "citations": [
    {"kind": "tool", "system": "billing", "ref": "INV-2291", "score": null},
    {"kind": "doc", "docId": "runbook-export-scheduler", "url": "https://wiki/runbooks/export", "score": 0.87}
  ],
  "proposedAction": {"tool": "billing__refund", "args": {"invoiceId": "INV-2291", "amount": 1499.00}, "requiresApproval": true, "approvalToken": "apr-3d81-…"},
  "degraded": [],
  "timing": {"retrievalMs": 74, "toolMs": 136, "modelMs": 1840, "totalMs": 2210},
  "usage": {"inputTokens": 4120, "outputTokens": 188, "costInr": 0.09}
}
```

The same question with the billing server down — the answer is still useful, and it says what it could not verify:

```json
{
  "answer": "The export failure is ERR_4417, a stale lock from the 02:10 deploy [docs]. I cannot check the invoice: the billing system is unavailable, so I cannot confirm a duplicate charge or propose a refund.",
  "degraded": ["billing"],
  "proposedAction": null,
  "timing": {"retrievalMs": 71, "toolMs": 0, "modelMs": 1620, "totalMs": 1790}
}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| API gateway | token + request | forwarded request | `sub=priya@acme` |
| `ChatController` | `ChatRequest` | SSE stream | 14 events |
| `ResearchOrchestrator` | question | budgeted fan-out | 3 sources |
| `RetrievalAdvisor` | question | 3 chunks ≥ 0.55 | 74 ms |
| MCP clients | 2 tool calls | summaries | 136 ms |
| `ApprovalService` | args hash | pending token | `apr-3d81` |
| `SessionService` | `conv-91a4` | view of 9 events | 3 turns |

The weekly numbers this turn rolls up into, which is how you know the system is healthy without reading logs:

```output
conversations          18,442 / week
answers with citation  96.1%
refusals               3.2%      (up 0.4 — corpus gap, ticket RET-311)
p95 latency            6.8 s     (SLO 8 s)
writes without approval 0
cost per conversation  ₹0.09     (budget ₹0.12)
```

:::pull
Every number above is a project in this course: the citation rate is track 3, the latency is track 5, the zero is track 4, and the cost is track 1.
:::



## 19.9 Definition of done

- [ ] Six phases shipped, each behind a flag.
- [ ] All eight acceptance criteria verified with a test or a measurement.
- [ ] Timeout chain documented, smallest first.
- [ ] SLOs and alerts configured.
- [ ] Runbook written and rehearsed once.
- [ ] Cost model reconciled against a real week.
- [ ] A demo script that shows the degraded mode on purpose.

:::exercise[Exercise 19.1 · Grade the capstone]{id="scorecard" labels="Phased delivery, each shippable,Citation or refusal on every answer,Approval on every write,Tenant isolation proven,Timeout chain documented,Degraded mode demonstrated,Runbook rehearsed" scale="4"}
:::

Last section: the standards reference. The checklists you keep open while you build, rather than read once.
