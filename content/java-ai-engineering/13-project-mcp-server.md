---
section: "13"
title: "Project 4.1 — Expose an order service over MCP"
kicker: "Track 4 · MCP"
abstract: "The order service already has a REST API. MCP turns a narrow, described subset of it into tools any client can discover. The work is tool design, schema discipline, and choosing a transport that fits your deployment."
time: "28 min"
order: 13
outcomes:
  - "Expose service methods as MCP tools with Spring AI annotations"
  - "Choose between stdio and streamable HTTP, and legacy vs modern protocol"
  - "Design tool names, descriptions and schemas a model can use correctly"
  - "Test an MCP server with a real client, not a curl command"
---

## 13.1 Brief

The order service answers REST calls for the storefront. Three internal teams now want an assistant to answer "where is order 88213?" and "what did we ship to Pune last week?". Each team has a different model, a different client, and none of them wants a bespoke integration.

Expose four tools over MCP: `getOrder`, `searchOrders`, `getShipment`, `listReturns`. Read-only. No write tools in v1 — deliberately.

:::key[What MCP actually buys you]
One integration, many clients. The alternative is a bespoke function-calling schema per vendor, per model, per team — and every one of them drifts from the API. MCP standardises discovery (`tools/list`), invocation (`tools/call`) and the schema description, so the client can be written once.
:::

## 13.2 Acceptance criteria

1. Four read-only tools, each with a name, a description and a JSON Schema input.
2. A tool call with an invalid argument returns a structured error the model can act on — never a stack trace.
3. `tools/list` returns descriptions under 200 characters that state what the tool is *for*.
4. Transport: streamable HTTP for the deployed service; stdio available for local development and IDE clients.
5. Protocol: `MODERN` (the stateless 2026-07-28 revision) in production; legacy Streamable HTTP clients still supported.
6. A caller without the `orders:read` scope gets `DENIED` per call, not per connection.
7. Every call is logged with caller, tool, argument hash, latency and result size.
8. p95 tool latency ≤ 300 ms for `getOrder`, ≤ 800 ms for `searchOrders`.

## 13.3 Which protocol and transport

| Choice | When | Trade-off |
| --- | --- | --- |
| **stdio** | Local dev, IDE plugins, CLI agents | One client process; no auth; dies with the client |
| **Streamable HTTP** (legacy) | Existing clients, session state needed | Server holds sessions; sticky routing; harder to scale |
| **Streamable HTTP, MODERN (2026-07-28)** | Horizontally scaled deployments | Stateless: no `initialize` handshake, no session; every request carries protocol version and capabilities |

The modern revision is the one to build for now. It removes the handshake and the session, which means any instance can serve any request — the same property you already expect from an HTTP service.

```yaml
spring:
  ai:
    mcp:
      server:
        name: orders-mcp
        version: 1.0.0
        protocol: MODERN
        type: SYNC
```

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

## 13.4 Tool design is the whole job

A tool the model calls wrongly is worse than no tool. Four rules, each learned from a specific failure:

- **One intent per tool.** `searchOrders(customer, status, from, to, minValue)` looks convenient and gets called with three guessed filters. Split it into `findOrdersByCustomer` and `findOrdersByDateRange`.
- **Name it as a verb plus an object.** `getOrder`, not `orders`. The name is the strongest signal the model has.
- **Put the "when" in the description.** Not "Returns an order" but "Use when the user gives an order id and asks about status, items or delivery." The model routes on the description.
- **Return something small.** A 400-line order JSON burns 3,000 tokens. Return a summary record with the fields an assistant can talk about.

```java
@Component
class OrderTools {

    private final OrderRepository orders;
    private final ShipmentClient shipments;
    private final AuditLog audit;

    @McpTool(name = "getOrder",
            description = "Use when the user gives an order id and asks about its status, items or delivery.")
    OrderSummary getOrder(
            @McpToolParam(description = "Order id, e.g. ORD-88213") String orderId) {

        var order = orders.findRequired(OrderId.parse(orderId));
        audit.record("getOrder", orderId);
        return OrderSummary.from(order);      // 8 fields, not the entity graph
    }

    @McpTool(name = "findOrdersByCustomer",
            description = "Use when the user names a customer or account and asks for recent orders.")
    List<OrderSummary> findOrdersByCustomer(
            @McpToolParam(description = "Customer email or account id") String customer,
            @McpToolParam(description = "Max results, 1-20", required = false) Integer limit) {

        int n = limit == null ? 10 : Math.clamp(limit, 1, 20);
        return orders.findByCustomer(customer, n).stream().map(OrderSummary::from).toList();
    }
}
```

```java
public record OrderSummary(
        String orderId,
        String status,
        String customer,
        Instant placedAt,
        String currency,
        BigDecimal total,
        int itemCount,
        String trackingUrl) {}
```

:::warn[Common error 13.4.a — returning the entity]
Returning a JPA entity to a tool serialises lazy collections, triggers N+1 queries, and can leak internal columns into a model's context where they may be repeated back to a user. Define a `*Summary` record for every tool. It is also the natural place to redact.
:::

## 13.5 The call path

```mermaid
sequenceDiagram
    autonumber
    participant M as Model / client
    participant G as MCP gateway (auth)
    participant S as orders-mcp
    participant D as Postgres
    M->>G: tools/call getOrder {orderId: ORD-88213}
    G->>G: validate token, scope orders:read
    G->>S: forward, with caller identity
    S->>S: validate args against JSON Schema
    S->>D: select ...
    D-->>S: row
    S-->>G: OrderSummary (structured content)
    G-->>M: result + audit row
```

Validation happens twice on purpose: the SDK validates against the schema you declared (2020-12), and the tool validates against domain rules (`OrderId.parse` throws on a malformed id). The first protects the model from your mistakes; the second protects your database from the model's.

## 13.6 Structured errors

```java
@McpTool(name = "getOrder", description = "...")
McpToolResult getOrder(@McpToolParam(description = "Order id, e.g. ORD-88213") String orderId) {
    try {
        return McpToolResult.ok(OrderSummary.from(orders.findRequired(OrderId.parse(orderId))));
    } catch (OrderNotFoundException e) {
        return McpToolResult.error("ORDER_NOT_FOUND",
                "No order with id " + orderId + ". Try findOrdersByCustomer instead.");
    } catch (IllegalArgumentException e) {
        return McpToolResult.error("INVALID_ID",
                "Order ids look like ORD-12345. You passed: " + orderId);
    }
}
```

The error text is a *hint for the next call*, not an apology. A model that receives "try findOrdersByCustomer instead" recovers in one round; a model that receives a 500 gives up or loops.

## 13.7 Testing with a real client

```java
@SpringBootTest(webEnvironment = RANDOM_PORT)
class OrderToolsIT {

    @Test
    void lists_and_calls_tools_over_streamable_http() {
        var transport = HttpClientStreamableHttpTransport.builder("http://localhost:" + port)
                .endpoint("/mcp").build();

        try (var client = McpClient.sync(transport).build()) {
            client.initialize();

            var tools = client.listTools().tools();
            assertThat(tools).extracting(Tool::name)
                    .contains("getOrder", "findOrdersByCustomer", "getShipment", "listReturns");

            var result = client.callTool(new CallToolRequest("getOrder",
                    Map.of("orderId", "ORD-88213")));
            assertThat(result.content().toString()).contains("ORD-88213");
        }
    }

    @Test
    void invalid_id_returns_a_structured_error_not_a_stack_trace() {
        // ... assert content contains INVALID_ID and no "Exception"
    }
}
```

:::tip[Test the description, not just the code]
Add a test that asserts every tool has a description under 200 characters and a non-empty `when to use` clause. It is a lint, and it catches the tool that was added in a hurry with `description = ""` — which the model will then call at random.
:::

## 13.8 What you get back

What a client sees: the tool list it discovers, one call, and the error shape that lets a model recover.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/list"}
```

```json
{
  "jsonrpc": "2.0", "id": 1,
  "result": {
    "tools": [
      {"name": "getOrder", "description": "Use when the user gives an order id and asks about its status, items or delivery.",
       "inputSchema": {"type": "object", "properties": {"orderId": {"type": "string", "description": "Order id, e.g. ORD-88213"}}, "required": ["orderId"]}},
      {"name": "findOrdersByCustomer", "description": "Use when the user names a customer or account and asks for recent orders.",
       "inputSchema": {"type": "object", "properties": {"customer": {"type": "string"}, "limit": {"type": "integer", "minimum": 1, "maximum": 20}}}},
      {"name": "getShipment", "description": "Use when the user asks where a package is or when it will arrive."},
      {"name": "listReturns", "description": "Use when the user asks what has been returned in a date range."}
    ]
  }
}
```

One call, and the structured content the model receives:

```json
{"jsonrpc":"2.0","id":2,"method":"tools/call",
 "params":{"name":"getOrder","arguments":{"orderId":"ORD-88213"}}}
```

```json
{
  "jsonrpc": "2.0", "id": 2,
  "result": {
    "content": [{"type": "text", "text": "{\"orderId\":\"ORD-88213\",\"status\":\"SHIPPED\",\"customer\":\"acme@example.com\",\"placedAt\":\"2026-11-18T06:12:00Z\",\"currency\":\"INR\",\"total\":2499.00,\"itemCount\":3,\"trackingUrl\":\"https://track/88213\"}"}],
    "isError": false
  }
}
```

Eight fields, 214 bytes. The entity behind it has 40 columns and two lazy collections — returning that would have cost about 2,800 tokens and leaked internal ids into a model's context.

The error a model can act on, instead of a stack trace:

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call",
 "params":{"name":"getOrder","arguments":{"orderId":"88213"}}}
```

```json
{
  "jsonrpc": "2.0", "id": 3,
  "result": {
    "content": [{"type": "text", "text": "INVALID_ID: Order ids look like ORD-12345. You passed: 88213. Try findOrdersByCustomer instead."}],
    "isError": true
  }
}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| MCP client | `tools/list` | 4 tool descriptors | 4 schemas |
| `OrderTools` | `{orderId: "ORD-88213"}` | `OrderSummary` | 8 fields, 214 B |
| `OrderRepository` | `OrderId` | entity | 40 columns |
| `AuditLog` | tool, id | row | 1 per call |
| Client model | error text | corrected call | `ORD-88213` on retry |

:::tip[Count the bytes]
Log the serialised size of every tool result. A tool that returns 20 KB is a tool that will eventually overflow a context window on a busy conversation — and it will do it for one caller, at random, in a way you cannot reproduce locally.
:::



## 13.9 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Tool returns a huge payload | Client context overflows | Summary records, hard cap on list results |
| Ambiguous tool names | Model picks `getOrder` for a customer question | Descriptions state the trigger; merge or rename |
| Schema drift | Client fails validation on a new required field | Treat the tool schema as a public API: additive changes only |
| Session state in legacy transport | Requests land on the wrong instance | Use MODERN (stateless) or sticky sessions |
| Slow `searchOrders` | Client times out, model retries | Index the query path; cap the date range in the schema |

## 13.10 Definition of done

- [ ] Four tools, each with a `when to use` description and a summary return type.
- [ ] Structured errors with a recovery hint.
- [ ] Schema-validated arguments, plus domain validation.
- [ ] MODERN protocol in production, stdio documented for local use.
- [ ] An integration test using a real MCP client.
- [ ] Audit row per call, with caller identity.
- [ ] p95 latency per tool measured and recorded.

:::exercise[Exercise 13.1 · Grade the MCP server]{id="checklist" items="One intent per tool;Descriptions state when to use;Summary records, not entities;Structured errors with hints;Schema validation plus domain validation;MODERN protocol, stateless;Integration test with a real client;Audit row per call"}
:::

Next: the other side. An agent that discovers and calls these tools, and survives the server being down.
