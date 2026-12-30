# Day 20 — Event-Driven Architecture

## Definition

Event-Driven Architecture (EDA) is an architectural style in which components publish events describing facts that have occurred, and interested consumers react to those events independently. Producers do not need to directly invoke every consumer.

- **Event:** A fact about something that happened, such as OrderCreated.
- **Producer:** Publishes events.
- **Event broker:** Routes, buffers or retains events according to its messaging model.
- **Consumer:** Subscribes to relevant events and performs its own work.

## Real-Life Example

An online store creates an order and publishes an OrderCreated event. Inventory reserves stock, notifications send an order-received message, analytics records the event, and shipping can prepare a pending fulfillment record. Actual dispatch must wait for the required inventory and payment confirmations.

A new analytics subscriber can consume the event without changing the order service, provided the existing event contract contains the information it needs.

## How It Works

1. The order service persists the order.
2. It reliably publishes an OrderCreated event, for example using a transactional outbox.
3. The broker delivers the event to each relevant independent subscription.
4. Consumers process the event at their own pace, update their state and optionally publish further events.
5. Failed processing is retried according to a bounded policy or moved to a dead-letter queue for investigation.

```mermaid
flowchart TD
    A[Customer] --> O[Order Service]
    O --> DB[(Order and Outbox)]
    DB --> R[Outbox Relay]
    R -->|OrderCreated| B[Event Broker]
    B --> I[Inventory Subscription]
    B --> N[Notification Subscription]
    B --> S[Shipping Subscription]
    B --> X[Analytics Subscription]
    I --> W[Reserve Stock]
    N --> E[Send Order Received Email]
    S --> F[Prepare Pending Fulfillment]
    X --> T[Record Event]
```

## Key Design Considerations

- **Reliable publication:** A transactional outbox records the business update and pending event in the same database transaction.
- **Duplicate events:** At-least-once delivery may produce duplicates. Use idempotent consumers.
- **Eventual consistency:** Services may temporarily have different views while events are being processed.
- **Ordering:** Global ordering is not usually guaranteed. Use appropriate ordering keys, sequence numbers or versions when needed.
- **Failures:** Use bounded retries, backoff, dead-letter queues and monitoring.
- **Event contracts:** Maintain compatible schema versions and stable event identifiers.
- **Observability:** Correlation IDs help trace an event across services.

## When to Use What

| Requirement | Approach |
| --- | --- |
| Immediate result from another service | Synchronous HTTP or RPC |
| One background task distributed among workers | Work queue |
| Several independent services react to the same event | Event-driven publish/subscribe |
| Multi-service workflow with explicit progress and compensation | Saga with orchestration or choreography |
| Replay historical events or process streams | Retained event log or event streaming platform |

RabbitMQ, Apache Kafka and managed messaging services can support event-driven systems with different routing, retention and delivery guarantees.

## Pros and Cons

| Pros | Cons |
| --- | --- |
| Loosely coupled services | More difficult end-to-end debugging |
| Independent consumer scaling | Eventual consistency and ordering challenges |
| Easy to add compatible subscribers | Requires event contract management |
| Asynchronous work and failure isolation | Duplicate handling and broker operations add complexity |

## Key Takeaways

- Events describe facts; commands request actions.
- Independent subscribers can each receive the same event, unlike competing workers sharing one work queue.
- EDA does not automatically guarantee exactly-once processing or successful business workflows.
- Use reliable publication, idempotency and failure handling to protect business operations.
- Synchronous APIs and event-driven messaging can coexist in the same system.
