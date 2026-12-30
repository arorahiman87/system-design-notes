# Day 17 — Circuit Breaker, Retry & Exponential Backoff

## Definition

Resilience patterns help distributed systems handle temporary failures and prevent unhealthy dependencies from causing cascading failures.

| Pattern | Purpose |
| --- | --- |
| Retry | Repeat an operation after a suitable transient failure. |
| Exponential Backoff | Increase the waiting time between retry attempts. |
| Jitter | Randomize retry delays to reduce synchronized traffic spikes. |
| Circuit Breaker | Temporarily stop calls to a repeatedly failing dependency. |

## Real-Life Example

An online store calls a payment service that becomes temporarily unavailable. Retrying may recover from a brief outage, but repeated immediate requests can overload the service. Backoff reduces retry pressure, while a circuit breaker stops calls when failures persist.

## How It Works

### Retry and Exponential Backoff

- Retry only suitable transient failures, with a maximum attempt count and overall deadline.
- Example waiting intervals: 1, 2, 4 and 8 seconds, capped at a configured maximum.
- Add jitter so multiple clients do not retry simultaneously.
- Use idempotency protection for operations with side effects, such as payments.

### Circuit Breaker States

| State | Behavior |
| --- | --- |
| Closed | Requests flow normally; failures are monitored. |
| Open | Requests to the dependency are blocked; return a fast failure or appropriate fallback. |
| Half-open | Allow limited test requests to evaluate recovery. |

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: Failure threshold reached
    Open --> HalfOpen: Cooldown elapsed
    HalfOpen --> Closed: Recovery confirmed
    HalfOpen --> Open: Failure persists
```

## When to Use What

| Situation | Approach |
| --- | --- |
| Temporary network or service failure | Bounded retry |
| Downstream service overloaded | Exponential backoff with jitter |
| Persistent dependency failure | Circuit breaker |
| Invalid request or permanent error | Fail without retrying |

Do not retry circuit-open errors indiscriminately. Coordinate retry policies and timeouts across service layers.

## Pros and Cons

| Pros | Cons |
| --- | --- |
| Improves recovery from transient failures | Retries can increase traffic and latency |
| Reduces pressure on unhealthy services | Backoff may delay successful operations |
| Helps prevent cascading failures | Circuit thresholds and recovery policies require tuning |

## Key Takeaways

- Retry attempts recovery; backoff and jitter control retry pressure.
- A circuit breaker isolates unhealthy dependencies instead of repairing them.
- Use timeouts, bounded retries and idempotency to avoid resource exhaustion and duplicate side effects.
- Monitor failure rates, retry counts, latency and circuit state transitions.
