---
section: "15"
title: "Project 4.3 — A gateway that assumes the model is hostile"
kicker: "Track 4 · MCP"
abstract: "Tools are a remote code execution surface with a natural-language front door. Put a gateway in front: OAuth2 identity, per-tool authorisation, argument inspection, audit, rate limits, and a human in the loop for anything that writes."
time: "30 min"
order: 15
outcomes:
  - "Authorise per tool and per caller, not per connection"
  - "Detect and block the confused-deputy and injection patterns"
  - "Produce an audit trail that answers 'who did what, on whose behalf'"
  - "Map your controls onto the OWASP LLM risks"
---

## 15.1 Brief

Three teams now call your MCP servers. One of them routes every tool call through an LLM that reads customer-supplied text — which means an attacker can put instructions in a support ticket and the model will follow them with your service's credentials.

Build a gateway between clients and servers that answers one question for every call: *is this caller allowed to do this thing, on this data, right now?*

:::key[The framing that makes this tractable]
Do not try to make the model behave. Make the gateway unable to be tricked. Authorisation is deterministic code that runs after the model has decided; a prompt injection can change what the model *wants*, but it cannot change what the gateway *permits*.
:::

## 15.2 Acceptance criteria

1. OAuth2 bearer tokens; the gateway is a resource server and validates audience and expiry.
2. Each tool declares a required scope; a missing scope returns `DENIED` with no side effect.
3. Arguments are inspected against a per-tool policy (allowlists, length, regex, id format) before forwarding.
4. Per-caller rate limit (calls/minute) and a per-tool global limit.
5. Every call writes an audit row: caller subject, on-behalf-of, tool, argument hash, decision, latency.
6. Write tools require an approval token bound to the exact arguments; approval is out-of-band.
7. Server responses are redacted (PII patterns) before returning to the client.
8. No tool may cause the gateway to make an outbound call to an unlisted host.

## 15.3 The control plane

```mermaid
flowchart LR
    C["MCP client"] -->|"Bearer token"| G["Gateway"]
    G --> A{"Token valid?<br/>aud, exp, scope"}
    A -->|"no"| D1["401"]
    A -->|"yes"| P{"Tool policy<br/>args + scope"}
    P -->|"deny"| D2["DENIED + audit"]
    P -->|"allow"| R{"Rate limit"}
    R -->|"over"| D3["429 + audit"]
    R -->|"ok"| F["Forward to server"]
    F --> S1["orders-mcp"]
    F --> S2["billing-mcp"]
    F --> RD["Redact PII"]
    RD --> C
    G -.->|"every decision"| AU[("audit log")]
```

## 15.4 Per-tool authorisation

```java
record ToolPolicy(String tool, String requiredScope, Predicate<Map<String, Object>> argCheck,
                  boolean write, RateLimit limit) {}

@Component
class ToolPolicyRegistry {

    private final Map<String, ToolPolicy> policies = Map.of(
        "orders__getOrder", new ToolPolicy("orders__getOrder", "orders:read",
                args -> OrderId.isValid((String) args.get("orderId")), false, RateLimit.of(120, MINUTES)),

        "orders__findOrdersByCustomer", new ToolPolicy("orders__findOrdersByCustomer", "orders:read",
                args -> args.get("limit") == null || ((Number) args.get("limit")).intValue() <= 20,
                false, RateLimit.of(60, MINUTES)),

        "billing__refund", new ToolPolicy("billing__refund", "billing:write",
                args -> isPositive((Number) args.get("amount"))
                        && ((Number) args.get("amount")).doubleValue() <= 50_000,
                true, RateLimit.of(5, MINUTES))
    );

    ToolPolicy require(String tool) {
        var policy = policies.get(tool);
        if (policy == null) throw new DeniedException("tool not allowlisted: " + tool);
        return policy;
    }
}
```

:::warn[Common error 15.4.a — allowlisting at connection time]
Checking scopes once when the client connects means a token that expires mid-session keeps working, and a tool added later inherits no policy. Check per call, on the tool name, against a registry that fails closed for unknown tools. An unknown tool must be a denial, never a pass-through.
:::

## 15.5 The confused deputy

The classic failure: the gateway holds a broad service credential, the model is told to call `getOrder` for a customer, and it supplies a different customer's order id from text the attacker wrote. The gateway has permission; the attacker should not.

The fix is that the *effective* identity is the intersection of the caller and the subject:

```java
AuthorizedCall authorize(McpCall call, Jwt caller) {
    var policy = policies.require(call.tool());

    if (!caller.getClaimAsStringList("scope").contains(policy.requiredScope())) {
        return AuthorizedCall.denied("missing scope " + policy.requiredScope());
    }
    if (!policy.argCheck().test(call.arguments())) {
        return AuthorizedCall.denied("argument policy rejected the call");
    }

    // the caller may only act on its own tenant, whatever the model asked for
    String tenant = caller.getClaimAsString("tenant_id");
    if (call.arguments().containsKey("tenantId")
            && !tenant.equals(call.arguments().get("tenantId"))) {
        return AuthorizedCall.denied("tenant mismatch");
    }

    return AuthorizedCall.allowed(tenant, policy);
}
```

The last check is the one that matters. The model will happily pass a `tenantId` it read in a document. The gateway compares it to the token's claim and refuses.

## 15.6 Argument inspection, not prompt inspection

You cannot reliably detect a prompt injection in text — it is an unsolved problem, and a regex that blocks "ignore previous instructions" is defeated by a synonym. So inspect what you *can*: the arguments of a tool call are structured data with a known schema.

| Check | Example | Blocks |
| --- | --- | --- |
| Format | `OrderId.isValid` | Hallucinated ids, injection payloads in an id field |
| Range | refund ≤ ₹50,000 | "refund the whole invoice" |
| Allowlist | team names in a set | Reassignment to a non-existent team |
| Length | note ≤ 2,000 chars | Context flooding |
| Cross-field | `from ≤ to` on date ranges | Full-table scans disguised as a query |

```java
boolean isPositive(Number n) { return n != null && n.doubleValue() > 0; }
```

:::note[Note 15.6.a — where prompt injection actually lands]
Injection does not need to make the model say something wrong. It needs to make the model *call a tool* with arguments the attacker chose. That is why the argument policy is the primary control and the prompt is not: the attack has to pass through a schema, a range check and an identity check to succeed.
:::

## 15.7 Audit and redaction

```java
record AuditEntry(
        String callerSubject,
        String onBehalfOf,
        String tool,
        String argumentHash,     // sha-256 of canonical JSON, not the raw values
        String decision,         // ALLOW | DENY | ERROR
        String reason,
        int resultBytes,
        long latencyMs,
        Instant at) {}
```

Hash the arguments rather than storing them: you get correlation and non-repudiation without copying customer data into a log that is retained for seven years and read by half the company. Store the raw arguments only for write tools, in a separate access-controlled table, with a retention policy.

```java
String redact(String text) {
    text = EMAIL.matcher(text).replaceAll("[email]");
    text = PHONE_IN.matcher(text).replaceAll("[phone]");
    text = AADHAAR.matcher(text).replaceAll("[id]");
    text = CARD.matcher(text).replaceAll("[card]");
    return text;
}
```

## 15.8 Mapping onto the OWASP LLM risks

| OWASP LLM risk | Control in this gateway |
| --- | --- |
| LLM01 Prompt injection | Argument policy, allowlisted tools, no free-text command execution |
| LLM02 Insecure output handling | Output never executed; redaction before return; schema validation |
| LLM04 Model denial of service | Rate limits per caller and per tool; argument size caps |
| LLM05 Supply chain | Pinned MCP server versions; reviewed tool descriptions |
| LLM06 Excessive agency | Read-only by default; write tools behind approval; per-tool scopes |
| LLM07 System prompt leakage | No secrets in prompts; prompts treated as public |
| LLM08 Vector and embedding weaknesses | Tenant-scoped retrieval; RLS in the database (section 12) |
| LLM10 Unbounded consumption | Token budget per request; tool round limit (section 5) |

:::tip[Two controls do most of the work]
If you can only ship two things this quarter: per-tool authorisation checked per call, and human approval on every write tool. Everything else is defence in depth around those two.
:::

## 15.9 What you get back

Four responses from the gateway, each one a decision you can audit afterwards.

A valid read call:

```http
POST /mcp HTTP/1.1
Authorization: Bearer eyJhbGciOi...
Content-Type: application/json

{"jsonrpc":"2.0","id":7,"method":"tools/call","params":{"name":"orders__getOrder","arguments":{"orderId":"ORD-88213"}}}
```

```json
{"jsonrpc":"2.0","id":7,"result":{"content":[{"type":"text","text":"{...OrderSummary...}"}],"isError":false}}
```

An expired token — rejected before any policy runs:

```output
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="JWT expired at 2026-11-26T08:41:02Z"
```

The right token, the wrong scope:

```json
{"jsonrpc":"2.0","id":8,"error":{"code":-32003,"message":"DENIED: missing scope billing:write"}}
```

The interesting one — a caller with the right scope, whose *arguments* come from a document the attacker wrote. The model passed `tenantId` from the text; the gateway compares it to the token:

```json
{"jsonrpc":"2.0","id":9,"method":"tools/call",
 "params":{"name":"billing__refund","arguments":{"invoiceId":"INV-2291","amount":1499.00,"tenantId":"9a41-attacker"}}}
```

```json
{"jsonrpc":"2.0","id":9,"error":{"code":-32003,"message":"DENIED: tenant mismatch (token=8c2f, arguments=9a41)"}}
```

The audit rows behind those four decisions — note that reads store a hash, writes store the values:

```sql
SELECT subject, tool, decision, reason, args_hash, latency_ms FROM mcp_audit ORDER BY at DESC LIMIT 4;
```

```output
 subject        | tool            | decision | reason               | args_hash | latency
----------------+-----------------+----------+----------------------+-----------+--------
 priya@acme     | billing__refund | DENY     | tenant mismatch      | 3c7d…a90  | 1
 priya@acme     | billing__refund | DENY     | missing scope        | 81ba…4f2  | 0
 ravi@acme      | orders__getOrder| ALLOW    | policy ok            | 9f2a…c41  | 62
 —              | (any)           | DENY     | token expired        | —         | 0
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| Resource server | `Authorization` header | `Jwt` | `sub=priya@acme`, `tenant_id=8c2f` |
| `ToolPolicyRegistry` | tool name | `ToolPolicy` | scope `billing:write` |
| Argument policy | args map | allow or deny | `amount ≤ 50000` |
| `TenantGuard` | token claim + args | allow or deny | mismatch → deny |
| `AuditLog` | decision | row | hash for reads |

:::warn[The 401 is not the dangerous one]
Expired tokens and missing scopes are loud; they appear in dashboards. The dangerous denial is the fourth row — a *correctly authenticated* caller making a well-formed request with arguments an attacker chose. That is the one that never pages anyone, and the one the argument policy and tenant guard exist for.
:::



## 15.10 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Token reused across tenants | Cross-tenant data in one response | Tenant claim compared to arguments; RLS behind it |
| Approval token replayed | Same refund approved twice | Bind to argument hash + single use + expiry |
| Tool added without a policy | New tool callable by anyone | Unknown tool = denial |
| Audit log grows unbounded | Disk pressure | Partition by month; hash-only rows for reads |
| Gateway becomes the bottleneck | p95 latency up 40 ms | Policies are in-memory maps; no per-call DB read |

## 15.11 Definition of done

- [ ] OAuth2 resource server, audience and expiry validated.
- [ ] Per-tool scope check per call, unknown tools denied.
- [ ] Argument policy per tool, including a cross-field rule.
- [ ] Approval token bound to argument hash, single use, with expiry.
- [ ] Audit row per call, arguments hashed.
- [ ] Redaction on responses.
- [ ] Rate limits per caller and per tool.
- [ ] A test that a cross-tenant argument is denied with no side effect.

:::exercise[Exercise 15.1 · Grade the gateway]{id="checklist" items="Scope checked per call, not per connection;Unknown tool denied;Argument policy with ranges and allowlists;Cross-tenant argument denied;Approval token bound and single use;Audit with hashed arguments;Response redaction;Rate limits per caller and tool"}
:::

Next: track 5. Twenty tool calls in parallel, and the connection pool that decides whether that is fast or fatal.
