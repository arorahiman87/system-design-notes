# Day 14 — Message Queues

## 1. Definition

A message queue is an intermediary that holds messages until a consumer can process them. It allows services to communicate asynchronously, so a producer does not need to wait for the consumer to finish its work.

- **Producer:** Creates and publishes messages.
- **Queue:** Buffers messages awaiting processing.
- **Consumer:** Receives and processes messages.
- **Message broker:** Infrastructure that manages queues, delivery, and other messaging features.

## 2. Real-Life Example

Imagine a restaurant where a waiter takes orders and places numbered tickets on a kitchen order rail. A chef picks up tickets and prepares meals when capacity becomes available. During peak hours, tickets accumulate instead of requiring the waiter to stop accepting orders. Adding chefs can help clear the backlog.

The waiter is the producer, the order rail is the queue, the tickets are messages, and the chefs are consumers.

## 3. How It Works

1. A producer publishes a message describing a task, such as sending an order confirmation email.
2. The broker accepts and buffers the message according to its configured persistence and delivery guarantees.
3. An available consumer receives the message, typically through polling or broker-driven delivery.
4. The consumer processes the task.
5. In acknowledgement-based systems, the consumer acknowledges successful processing. The broker can then remove or mark the message as completed.
6. If processing fails before acknowledgement, the message may be redelivered according to the broker's configuration.

```mermaid
flowchart LR
    P[Producer] -->|Publish message| Q[Message Queue]
    Q -->|Deliver task| C1[Consumer 1]
    Q -->|Deliver another task| C2[Consumer 2]
    C1 -. Acknowledge .-> Q
    C2 -. Acknowledge .-> Q
```

In a competing-consumer model, workers share the workload. Each delivery attempt goes to one worker rather than being broadcast to all workers.

## 4. Example Architecture: E-Commerce

After accepting an order, the order service can schedule background tasks such as confirmation emails and shipment preparation. The customer receives an order confirmation without waiting for those background tasks to finish.

```mermaid
flowchart TD
    U[Customer] -->|Place order| O[Order Service]
    O -->|Persist order and outbox record| DB[(Order Database)]
    O -->|Order accepted| U
    DB --> R[Outbox Relay]
    R -->|Email task| EQ[Email Queue]
    R -->|Shipment task| SQ[Shipment Queue]
    EQ --> EW[Email Worker]
    SQ --> SW[Shipment Worker]
    EW --> E[Send Confirmation Email]
    SW --> S[Prepare Shipment]
```

The transactional outbox pattern stores the order and pending event in the same database transaction. A relay publishes the event or derived tasks afterward. This reduces the risk of accepting an order but losing its corresponding message. The relay and consumers must still tolerate duplicates.

## 5. Acknowledgements, Retries and Dead-Letter Queues

| Concept | Purpose |
| --- | --- |
| Acknowledgement (ACK) | Signals that a consumer has successfully handled a message. |
| Negative acknowledgement (NACK) | Signals unsuccessful processing; behavior depends on broker and configuration. |
| Visibility timeout | In some brokers, temporarily hides a received message from other consumers until it is deleted or becomes visible again. |
| Retry | Attempts processing again after a transient failure, ideally with bounded backoff and jitter. |
| Dead-letter queue (DLQ) | Isolates messages that cannot be processed after configured attempts, or meet other dead-letter conditions. |

```mermaid
flowchart TD
    Q[Message Queue] --> W[Worker]
    W --> D{Processing successful?}
    D -->|Yes| A[Acknowledge completion]
    D -->|No| R{Retry allowed?}
    R -->|Yes| B[Delayed retry with backoff]
    B --> Q
    R -->|No| DLQ[Dead-Letter Queue]
    DLQ --> I[Inspect and resolve failure]
```

A worker can crash after completing a side effect but before acknowledging the message. Redelivery may therefore repeat that side effect. Consumers should be idempotent, for example by recording processed message IDs or using a unique business operation identifier.

## 6. Delivery Guarantees

| Guarantee | Meaning | Trade-off |
| --- | --- | --- |
| At-most-once | A message is delivered zero or one time. | Loss is possible; duplicates are avoided at the delivery level. |
| At-least-once | A message may be delivered multiple times, assuming the configured reliability conditions hold. | Consumers must handle duplicates. |
| Exactly-once | A message or its effect is processed once within a defined guarantee boundary. | Requires stronger coordination; external side effects are not automatically covered. |

Durable queues, persistent messages, producer confirmations and consumer acknowledgements help improve reliability, but their guarantees depend on the broker, configuration and failure model.

## 7. Ordering, Scaling and Backpressure

- **Ordering:** FIFO queues can preserve enqueue or delivery order under certain conditions. Concurrent consumers, retries and redelivery can change completion order.
- **Parallel consumers:** Add workers to increase processing throughput when tasks are independent and downstream systems have capacity.
- **Backpressure:** Limit incoming traffic or consumer concurrency when the system cannot safely keep up.
- **Queue backlog:** If the average arrival rate remains higher than the processing rate, pending messages will continue to accumulate. A queue absorbs bursts but cannot solve a permanent capacity shortage.
- **Monitoring:** Track queue depth, oldest-message age, processing latency, publish and consume rates, retry counts and dead-letter volume.

## 8. When to Use

- Sending emails and notifications.
- Background image and video processing.
- E-commerce fulfillment tasks.
- Report generation and scheduled work.
- Decoupling services with different processing speeds.
- Handling temporary traffic spikes.
- Distributing independent tasks across multiple workers.

## 9. Pros and Cons

| Pros | Cons |
| --- | --- |
| Producers and consumers can operate independently. | Adds broker infrastructure and operational complexity. |
| Buffers temporary traffic spikes. | Backlogs increase end-to-end processing latency. |
| Supports independent worker scaling. | Duplicate delivery requires careful handling. |
| Enables responsive user-facing APIs. | Global ordering can be difficult to maintain. |
| Supports retries and failure isolation. | Debugging asynchronous workflows can be harder. |
| Helps isolate slow or temporarily unavailable consumers. | Broker failures and misconfiguration can cause delays or message loss. |

## 10. When to Use What

| Requirement | Approach |
| --- | --- |
| Immediate response from another service is required | Synchronous HTTP or RPC |
| Background work can finish later | Message queue |
| Distribute tasks across available workers | Work queue with competing consumers |
| Multiple independent services must each receive an event | Publish/subscribe with separate subscriptions or queues |
| A task must be retried safely | Acknowledgement-based queue with bounded retries and idempotent consumers |
| Tasks repeatedly fail | Dead-letter queue with monitoring and a recovery process |
| Strict ordering is required | Ordered queue or ordering-key groups, with appropriate consumer concurrency |
| Database update and event publication must be reliable together | Transactional outbox plus a reliable relay |

### Common Message Queue Technologies

- **RabbitMQ:** General-purpose message broker with routing, acknowledgements and work queues.
- **Amazon SQS:** Managed queue service with Standard and FIFO queue options.
- **Azure Service Bus:** Managed enterprise messaging with queues, topics and subscriptions.
- **Google Cloud Tasks:** Managed asynchronous task execution with configurable scheduling, retries and rate controls.

## 11. Key Takeaways

- Message queues decouple the producer from the consumer's execution timeline.
- Asynchronous processing improves responsiveness when background work does not need to finish immediately.
- Queues absorb temporary bursts, while sufficient consumer capacity is required to prevent sustained backlog growth.
- Acknowledgements and retries support failure recovery, but duplicate processing remains possible.
- Idempotent consumers, appropriate durability settings and effective monitoring are essential for reliable messaging.
- Ordering, delivery guarantees and throughput are design choices. Select them according to business requirements rather than assuming every queue behaves identically.
