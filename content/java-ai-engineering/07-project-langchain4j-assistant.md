---
section: "7"
title: "Project 2.1 — An AI feature as an interface"
kicker: "Track 2 · LangChain4j"
abstract: "The same extraction problem as project 1.1, rebuilt so the prompt has a signature. AiServices turns a Java interface into the prompt, the schema and the parser — and makes the whole thing testable without a network."
time: "26 min"
order: 7
outcomes:
  - "Express an AI capability as a typed Java interface"
  - "Control memory with an explicit policy instead of a default"
  - "Return token usage to the caller with Result<T>"
  - "Test the interface against a fake ChatModel"
---

## 7.1 Brief

The billing team wants the same thing every team wants: read a free-text support message, pull out the fields they care about, and store them. This time the code lives in a shared library used by three services, one of which is Quarkus and one of which is a nightly batch job. Spring's bean graph is not available.

That constraint picks the framework for you. It also gives the project a better shape: the capability becomes an interface with a method signature, and the prompt becomes an implementation detail behind it.

:::key[The idea]
`AiServices` is a proxy factory. You write `Invoice extract(String email)`, and LangChain4j builds the prompt from the annotations, asks the model for the object, and hands back an `Invoice`. The compiler now knows what your prompt returns.
:::

## 7.2 Acceptance criteria

1. `InvoiceExtractor.extract(String message)` returns an `Invoice` record, never a `String`.
2. Amounts are `BigDecimal` with a currency; a missing amount yields `Optional.empty()`, not zero.
3. The interface is usable from a plain `main`, a Spring service and a Quarkus bean, with no framework annotations.
4. Memory is explicit: a per-conversation window of 10 messages, cleared on request.
5. `Result<Invoice>` variant returns token usage so the caller can bill the extraction.
6. Tests run offline against a fake `ChatModel`, and one test asserts a malformed reply raises a typed exception.

## 7.3 The interface

```java
public interface InvoiceExtractor {

    @SystemMessage("""
            You extract invoice details from customer emails.
            Use only what the email says. If a field is absent, leave it empty —
            never infer an amount from a product name.
            """)
    @UserMessage("""
            Customer: {{customer}}
            Email:
            {{email}}
            """)
    Invoice extract(@V("customer") String customer, @V("email") String email);

    @SystemMessage("You are a helpful billing assistant. Be brief.")
    Result<String> ask(@MemoryId String conversationId, @UserMessage String question);
}
```

```java
public record Invoice(
        String invoiceNumber,
        Optional<BigDecimal> amount,
        String currency,
        Optional<LocalDate> dueDate,
        List<String> lineItems,
        Optional<String> purchaseOrder) {}
```

Two things to notice. The `@SystemMessage` is a text block in the interface — reviewable, diffable, next to the method it governs. And `Optional` in a record is a deliberate choice: a model that cannot find an amount should return nothing, and `BigDecimal.ZERO` would silently become a real invoice value downstream.

## 7.4 Wiring it

```java
public final class Extractors {

    public static InvoiceExtractor invoice(ChatModel model, ChatMemoryStore store) {
        return AiServices.builder(InvoiceExtractor.class)
                .chatModel(model)
                .chatMemoryProvider(id -> MessageWindowChatMemory.builder()
                        .id(id)
                        .maxMessages(10)
                        .chatMemoryStore(store)
                        .build())
                .build();
    }
}
```

```java
// a Spring service that happens to use the library
@Service
class BillingService {

    private final InvoiceExtractor extractor;

    BillingService(ChatModel model, ChatMemoryStore store) {
        this.extractor = Extractors.invoice(model, store);
    }

    InvoiceDraft draftFrom(Email email) {
        var invoice = extractor.extract(email.customerName(), email.body());
        return new InvoiceDraft(invoice.invoiceNumber(), invoice.amount(), invoice.currency());
    }
}
```

:::note[Note 7.4.a — the memory store is the multi-tenancy boundary]
`ChatMemoryStore` is the persistence SPI. Give each conversation its own id and store, and never a shared in-memory map keyed by a guessable string. In a multi-tenant service the conversation id must include the tenant, and the store must enforce it — the model does not know who is asking.
:::

## 7.5 Token usage and streaming

```java
Result<String> result = extractor.ask("conv-91", "Why was I charged twice?");
String answer = result.content();
int in = result.tokenUsage().inputTokenCount();
int out = result.tokenUsage().outputTokenCount();
```

For a UI, return `TokenStream` instead of `String` and the same interface streams:

```java
public interface SupportChat {
    @SystemMessage("Answer only from the provided ticket history.")
    TokenStream chat(@MemoryId String conversationId, @UserMessage String message);
}
```

```java
chat.chat(id, "summarise this ticket")
    .onPartialResponse(token -> sink.send(event("token", token)))
    .onToolExecuted(exec -> sink.send(event("tool", exec.request().name())))
    .onCompleteResponse(done -> sink.send(event("done", "")))
    .onError(sink::error)
    .start();
```

## 7.6 Testing without a network

```java
final class FakeChatModel implements ChatModel {

    private final Deque<String> replies = new ArrayDeque<>();

    FakeChatModel reply(String json) { replies.add(json); return this; }

    @Override
    public ChatResponse chat(ChatRequest request) {
        String next = replies.pollFirst();
        if (next == null) throw new IllegalStateException("no scripted reply left");
        return ChatResponse.builder().aiMessage(AiMessage.from(next)).build();
    }
}
```

```java
class InvoiceExtractorTest {

    @Test
    void extracts_a_complete_invoice() {
        var model = new FakeChatModel().reply("""
                {"invoiceNumber":"INV-2291","amount":1499.00,"currency":"INR",
                 "dueDate":"2026-12-05","lineItems":["Pro plan × 10"],"purchaseOrder":"PO-77"}
                """);
        var extractor = Extractors.invoice(model, new InMemoryChatMemoryStore());

        var invoice = extractor.extract("Acme", "Please pay INV-2291, ₹1,499 by 5 Dec. PO-77.");

        assertThat(invoice.invoiceNumber()).isEqualTo("INV-2291");
        assertThat(invoice.amount()).contains(new BigDecimal("1499.00"));
        assertThat(invoice.dueDate()).contains(LocalDate.of(2026, 12, 5));
    }

    @Test
    void absent_amount_is_empty_not_zero() {
        var model = new FakeChatModel().reply("""
                {"invoiceNumber":"INV-1","currency":"INR","lineItems":[]}
                """);
        var invoice = Extractors.invoice(model, new InMemoryChatMemoryStore())
                .extract("Acme", "Invoice INV-1 attached.");

        assertThat(invoice.amount()).isEmpty();
    }
}
```

:::tip[Assert the mapping, not the model]
`FakeChatModel` tests your mapping, your annotations and your defaults. It cannot tell you whether the prompt is any good — that is the job of the evaluation harness in section 9. Keep the two kinds of test separate and you will never be tempted to "fix" a quality problem by editing a unit test.
:::

## 7.7 What you get back

The interface returns a record, and the record prints. This is the whole point of the project: no parsing at the call site.

```java
var extractor = Extractors.invoice(model, store);

var invoice = extractor.extract(
        "Acme Corp",
        "Hi, please settle INV-2291 for ₹1,499 by 5 Dec against PO-77. "
      + "One line item: Pro plan × 10. Card on file was declined twice.");

System.out.println(invoice);
```

```output
Invoice[invoiceNumber=INV-2291, amount=Optional[1499.00], currency=INR,
        dueDate=Optional[2026-12-05], lineItems=[Pro plan × 10],
        purchaseOrder=Optional[PO-77]]
```

The model's raw reply, before the mapper turned it into that record:

```json
{"invoiceNumber":"INV-2291","amount":1499.00,"currency":"INR","dueDate":"2026-12-05","lineItems":["Pro plan × 10"],"purchaseOrder":"PO-77"}
```

An email with no amount — the case that separates a typed record from a `BigDecimal` defaulted to zero:

```java
var invoice = extractor.extract("Acme Corp", "Invoice INV-2304 attached, see PDF.");
System.out.println(invoice.amount());       // Optional.empty
System.out.println(invoice.dueDate());      // Optional[2026-12-19]
```

```output
Optional.empty
Optional[2026-12-19]
```

| Object | Receives | Returns | Sample |
| --- | --- | --- | --- |
| Caller | two `String` args | `Invoice` | compiled, typed |
| `AiServices` proxy | method call | `ChatRequest` | annotations rendered |
| `ChatModel` | `ChatRequest` | `ChatResponse` | 84 tokens out |
| Mapper | JSON string | `Invoice` | `amount=1499.00` |
| `ChatMemoryStore` | `conv-91` | 10 messages | 1 turn |

The token accounting you get back from the `Result` variant, which is how the billing team attributes cost to an email:

```output
content=Invoice[invoiceNumber=INV-2291, …]
inputTokenCount=412
outputTokenCount=84
finishReason=STOP
```

:::note[Why `Optional` earns its keep here]
`amount=Optional.empty` is a fact the caller must handle. `amount=0.00` is a fact the caller will silently store, and the first invoice run that charges zero rupees is a support ticket you cannot explain. The type system is doing the work a prompt cannot.
:::



## 7.8 Failure modes

| Failure | Symptom | Response |
| --- | --- | --- |
| Model returns prose instead of JSON | `RuntimeException` from the mapper | Catch at the service boundary, retry once with a repair instruction |
| Amount returned as a string | Deserialisation error | Use `BigDecimal` in the record; the mapper coerces numeric strings |
| Conversation id collision | Two users see each other's history | Tenant-prefixed ids, enforced in the store |
| Long email overflows the window | 400 from provider | Truncate with a token estimator before the call |
| Library used from Quarkus | `ChatModel` bean missing | Build the model explicitly with `OpenAiChatModel.builder()` |

## 7.9 Definition of done

- [ ] Interface with annotations; no prompt string in a service class.
- [ ] Domain record with `Optional` for genuinely optional fields.
- [ ] `ChatMemoryStore` implementation with tenant-scoped ids and a test for isolation.
- [ ] Fake model tests for the happy path, a missing field and a malformed reply.
- [ ] `Result<T>` variant returning token usage.
- [ ] No Spring import in the module that defines the interface.

:::exercise[Exercise 07.1 · Grade the interface]{id="checklist" items="Prompt lives with the method signature;Domain record uses Optional for absent data;Memory policy explicit, not defaulted;Tenant-scoped conversation ids;Fake model tests, no network;Token usage returned to caller;No framework import in the core module"}
:::

Next: the library grows a retriever and two tools, and the shape still holds.
