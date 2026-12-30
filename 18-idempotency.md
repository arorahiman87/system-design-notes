# Day 18 — Idempotency

## Definition

Idempotency means repeating the same logical operation has the same intended effect as performing it once. The response itself does not necessarily have to be identical.

## Real-Life Example

A customer pays ₹1,000 online. The payment succeeds, but the confirmation is lost due to a network timeout. The client retries the request.

Without idempotency, the retry could create another charge. With idempotency, the server recognizes the original operation and avoids charging the customer twice.

## How It Works

1. The client generates a unique idempotency key for each logical operation.
2. The server atomically reserves the key and records the operation as processing.
3. The server performs the operation and durably records its outcome.
4. Retries reuse the same key and request details.
5. If the operation has completed, the server returns the recorded result without repeating the side effect.
6. If it is still processing, the server returns an appropriate in-progress response or waits for completion.

```mermaid
flowchart TD
    C[Client request with idempotency key] --> A[API]
    A --> D{Atomically reserve or find key}
    D -->|New key| P[Execute operation]
    P --> S[Persist outcome]
    S --> R[Return result]
    D -->|Completed and matching| R
    D -->|Processing and matching| W[Return in-progress response or wait]
    D -->|Conflicting request details| E[Reject request]
```

## Important Design Considerations

- Use atomic reservation or a unique constraint to prevent concurrent requests from both executing.
- Scope keys to the relevant client and operation; reject reuse with conflicting request details.
- Retain keys for the expected retry window. Expiration limits duplicate protection.
- If a crash occurs after an external payment succeeds but before its result is saved, use downstream idempotency or transaction reconciliation. Atomic key reservation alone is insufficient.

## When to Use What

| Situation | Approach |
| --- | --- |
| Payments or order creation | Idempotency key with durable operation state |
| Duplicate message delivery | Deduplication using message or business-operation IDs |
| Setting a resource to a specific value | Naturally idempotent update |
| Incrementing a counter or creating a new resource | Explicit duplicate protection when retrying |

HTTP GET, PUT and DELETE are defined as idempotent methods in terms of their intended effect. POST is not inherently idempotent, but an API can implement idempotency for it.

## Pros and Cons

| Pros | Cons |
| --- | --- |
| Prevents duplicate business effects | Requires additional storage and coordination |
| Enables safer retries | Key retention and expiry require planning |
| Improves reliability during network failures | External side effects require careful recovery |

## Key Takeaways

- Same logical operation, same key; a new operation requires a new key.
- Protect concurrent requests and persist outcomes reliably.
- Idempotency prevents repeated intended effects; it does not guarantee exactly-once network delivery.
