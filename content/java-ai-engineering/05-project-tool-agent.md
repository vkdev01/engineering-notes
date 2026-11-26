---
section: "5"
title: "Project 1.3 — An agent with hands and memory"
kicker: "Track 1 · Spring AI"
abstract: "Tool calling, a session that survives a restart, and an approval gate before any write. The model proposes; the service authorises; a human confirms. Streaming, because this time someone is waiting."
time: "32 min"
order: 5
outcomes:
  - "Expose service methods as tools the model can call"
  - "Keep a conversation in a session log instead of a message list"
  - "Put a human approval gate in front of every write tool"
  - "Stream tokens and tool events over SSE"
---

## 5.1 Brief

The docs assistant from project 1.2 can only read. Give it three actions against the ticket system: look up a ticket, add an internal note, and reassign to another team. Then let an engineer hold a conversation about a ticket across several turns, on any instance behind the load balancer.

The hard part is not the tool calling. It is that two of those three actions *change state*, and one of them can page another team at 2 a.m.

:::key[The rule this project teaches]
A tool is an API endpoint that a language model can call with arguments it chose. That means every tool needs the same protections as an endpoint: authorization, validation, audit, idempotency and a rate limit. The model is an untrusted client.
:::

## 5.2 Acceptance criteria

1. Tools `getTicket`, `addInternalNote`, `reassignTicket` are available to the model, each with a JSON schema description.
2. `addInternalNote` and `reassignTicket` require an approval token issued by the user, not by the model; without it the tool returns `DENIED` and the model is told why.
3. Tool arguments are validated (ticket id format, note length ≤ 2,000, target team in an allowlist) before any side effect.
4. Conversation state lives in a session, not in JVM memory: a second instance can serve turn 5 after the first served turn 4.
5. `POST /api/v1/chat` streams SSE events: `token`, `tool_call`, `tool_result`, `done`.
6. A session older than 24 h is compacted on the next turn, keeping the last 10 turns plus a summary.
7. Every tool call is written to an audit table with caller, tool, arguments, result and latency.

## 5.3 The loop

```mermaid
sequenceDiagram
    autonumber
    participant U as Engineer
    participant API as ChatController (SSE)
    participant A as Agent service
    participant S as SessionService (JDBC)
    participant M as Model
    participant T as TicketTools
    U->>API: "Why is T-4471 stuck? Reassign it to platform."
    API->>A: chat(sessionId, message, approvalToken)
    A->>S: findOrCreate(sessionId)
    A->>S: append user message
    A->>M: prompt(view of session) + tool schemas
    M-->>A: tool_call getTicket(id=T-4471)
    A->>T: getTicket (read, no approval)
    T-->>A: ticket snapshot
    A->>S: append tool result
    A->>M: continue
    M-->>A: tool_call reassignTicket(id=T-4471, team=platform)
    A->>A: approval token valid for this tool+args?
    alt approved
        A->>T: reassign (idempotency key)
        A->>S: append result
    else not approved
        A-->>U: tool_call pending approval
    end
    A-->>API: stream tokens
    API-->>U: token, tool_call, tool_result, done
```

The agent loop is bounded: maximum five tool rounds per turn. An unbounded loop is how a $0.02 question becomes a $40 session.

## 5.4 Tools

```java
@Component
class TicketTools {

    private final TicketRepository tickets;
    private final AuditLog audit;
    private final ApprovalService approvals;

    @Tool(description = "Fetch a support ticket by id, including status, assignee and last update")
    TicketSnapshot getTicket(@ToolParam(description = "Ticket id, e.g. T-4471") String id) {
        return tickets.findRequired(TicketId.parse(id));   // throws on bad format
    }

    @Tool(description = """
            Add an internal note to a ticket. Internal notes are visible to staff only.
            Requires an approval token for this exact ticket and note text.
            """)
    ToolResult addInternalNote(
            @ToolParam(description = "Ticket id, e.g. T-4471") String id,
            @ToolParam(description = "Note body, max 2000 characters") String note,
            @ToolParam(description = "Approval token from the user, or empty") String approvalToken) {

        var ticketId = TicketId.parse(id);
        if (note.length() > 2000) return ToolResult.rejected("note too long");

        var decision = approvals.check(approvalToken, "addInternalNote",
                Map.of("id", id, "note", note));
        if (!decision.approved()) return ToolResult.rejected(decision.reason());

        tickets.addNote(ticketId, note, decision.actor());
        audit.record(decision.actor(), "addInternalNote", id, "ok");
        return ToolResult.ok("note added to " + id);
    }
}
```

:::warn[Common error 5.4.a — the model will invent an approval token]
If the approval token is a parameter the model can fill, it will eventually fill it with something plausible. The check must fail closed: an unknown, expired or mismatched token is a rejection, never a default-allow. Bind the token to the *exact* arguments so an approved note cannot be swapped for a different one after approval.
:::

## 5.5 Registering tools and the session

```java
@Configuration
class AgentConfig {

    @Bean
    ChatClient chatClient(ChatModel model, SessionService sessions, TicketTools tools) {
        return ChatClient.builder(model)
                .defaultSystem("""
                        You are an operations assistant for a support platform.
                        Use tools to read state. For any action that changes state,
                        explain what you will do and ask the user for approval first.
                        Never invent a ticket id, an assignee or an approval token.
                        """)
                .defaultTools(tools)
                .defaultAdvisors(
                        SessionAdvisors.builder(sessions)
                                .compaction(new TurnCountTrigger(20),
                                        WindowCompactionStrategy.builder().lastTurns(10).build())
                                .build())
                .build();
    }
}
```

```yaml
spring:
  ai:
    model:
      session:
        jdbc:
          enabled: true
```

With `spring-ai-starter-model-session-jdbc` on the classpath and a `DataSource` configured, the `SessionService` is auto-configured on JDBC. The session is an append-only log of events: messages, tool calls, tool results, compactions. The prompt is built from a *view* of that log.

:::note[Note 5.5.a — why a session and not a message list]
`ChatMemory` (now deprecated, removed in Spring AI 3.0) stored a flat list of messages per conversation id. A session stores structured events and appends a compaction boundary instead of deleting. That matters when a tool call and its result must never be split by a window — the model seeing a tool call with no result is a classic way to get a hallucinated result.
:::

## 5.6 Streaming the turn

```java
@RestController
class ChatController {

    private final ChatClient chatClient;

    @PostMapping(value = "/api/v1/chat", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    Flux<ServerSentEvent<String>> chat(@RequestBody ChatRequest request) {
        return chatClient.prompt()
                .user(request.message())
                .advisors(SessionAdvisors.session(request.sessionId()))
                .stream()
                .content()
                .map(token -> ServerSentEvent.builder(token).event("token").build())
                .concatWithValues(ServerSentEvent.builder("[DONE]").event("done").build());
    }
}
```

Streaming is not just cosmetics here: a five-round tool loop can take 12 seconds, and a spinner for 12 seconds reads as a broken product. Send `tool_call` events so the UI can say "looking up T-4471…" instead of "thinking…".

## 5.7 Bounding the loop

```java
@Component
class TurnBudget {

    private static final int MAX_TOOL_ROUNDS = 5;

    <T> T withBudget(Callable<T> turn) {
        var rounds = new AtomicInteger();
        ToolCallbacks bounded = ToolCallbacks.from(tools).filter(cb -> rounds.incrementAndGet() <= MAX_TOOL_ROUNDS);
        ...
    }
}
```

However you implement it — an advisor that counts tool results, or a custom `ToolCallback` wrapper — the number must exist in code and be logged when it trips. A turn that hits the limit returns a partial answer plus "I stopped after 5 tool calls", which is a debuggable outcome.

## 5.8 What you get back

A streamed turn with a tool call, an approval, and the audit trail. The SSE frames are what the console renders.

```http
POST /api/v1/chat HTTP/1.1
Accept: text/event-stream
Content-Type: application/json

{"sessionId": "conv-4a91", "message": "Why is T-4471 stuck? If it's waiting on platform, reassign it there.", "approvalToken": ""}
```

```output
event: token
data: Let me look at

event: tool_call
data: {"tool":"getTicket","args":{"id":"T-4471"}}

event: tool_result
data: {"tool":"getTicket","status":"ok","bytes":412}

event: token
data: T-4471 has been waiting 3 days on the platform team's queue.

event: token
data: I will reassign it to platform — this needs your approval.

event: tool_call
data: {"tool":"reassignTicket","args":{"id":"T-4471","team":"platform"},"state":"pending_approval","approvalToken":"apr-7f2c…"}

event: done
data: [DONE]
```

The user approves out of band; the next request carries the token and the same arguments:

```json
{
  "sessionId": "conv-4a91",
  "message": "approved",
  "approvalToken": "apr-7f2c-9e41-b7d0-2c88"
}
```

```output
event: tool_call
data: {"tool":"reassignTicket","args":{"id":"T-4471","team":"platform"}}
event: tool_result
data: {"tool":"reassignTicket","status":"ok","ticket":"T-4471","team":"platform"}
event: token
data: Done — T-4471 is now with the platform team.
event: done
data: [DONE]
```

The same call with a token minted for a *different* note — the check is on the argument hash, so it fails closed:

```output
event: tool_result
data: {"tool":"reassignTicket","status":"DENIED","reason":"approval token bound to different arguments"}
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| `ChatController` | `ChatRequest` | `Flux<ServerSentEvent>` | 9 events |
| `SessionService` | `conv-4a91` | view of 6 events | 2 turns |
| `ChatClient` | prompt + 3 tool schemas | tokens + tool calls | 2 rounds |
| `TicketTools` | `T-4471` | `TicketSnapshot` | 412 bytes |
| `ApprovalService` | token + arg hash | `Decision` | `approved(actor=priya)` |
| `AuditLog` | actor, tool, args | row | 2 rows |

The audit rows, which is the answer to "who moved this ticket at 3 a.m.":

```sql
SELECT actor, tool, args_hash, decision, at FROM tool_audit WHERE ticket = 'T-4471' ORDER BY at;
```

```output
 actor   | tool            | args_hash  | decision | at
---------+-----------------+------------+----------+----------------------
 priya   | getTicket       | 9f2a…c41   | ALLOW    | 2026-11-26 03:14:02
 priya   | reassignTicket  | 3c7d…a90   | ALLOW    | 2026-11-26 03:14:39
```

:::warn[The approval event is not a token]
The `approvalToken` in the `tool_call` event is an *identifier* for the pending action, not a permission. It becomes permission only when the user approves it out of band and the next request presents it. A model that echoes the identifier back does not thereby get approval.
:::



## 5.9 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Model calls a tool with a bad id | `IllegalArgumentException` inside the loop | Return a structured error to the model; it usually corrects |
| Tool is slow | Turn latency grows per round | Per-tool timeout; tool result becomes "timed out" |
| Two instances, one session | Turns interleave, history reorders | Version-checked appends in `SessionRepository` |
| Session grows unbounded | Cost per turn climbs | Compaction trigger at 20 turns, keep 10 |
| Injection via ticket text | Model reassigns a ticket it was told to | Approval gate + per-caller authorization; never trust model intent |

## 5.10 Definition of done

- [ ] Three tools, each with a description that states its side effects.
- [ ] Approval token bound to tool name + argument hash, failing closed.
- [ ] Session persisted in JDBC; a test restarts the context and continues the conversation.
- [ ] SSE emits `token`, `tool_call`, `tool_result`, `done`.
- [ ] Tool round limit enforced and logged.
- [ ] Audit row per tool call.
- [ ] A test that a write tool without a token returns `DENIED` and performs no write.

:::exercise[Exercise 05.1 · Grade the agent]{id="checklist" items="Every tool has a description stating side effects;Write tools require an approval token;Token bound to exact arguments;Tool arguments validated before side effects;Session persisted, not in JVM memory;Tool round limit enforced;Audit row per tool call;SSE streams tool events"}
:::

Next: the same assistant, instrumented. Tokens, cost, traces and a CI gate that stops a prompt regression before it ships.
