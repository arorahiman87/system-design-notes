# Rate Limiting

## 1. Definition

Rate limiting controls how frequently a client can access a system or API within a defined time period. It helps protect resources from excessive traffic, abuse, and unfair usage.

For example, an API may allow 100 requests per minute per authenticated user. Requests exceeding the configured limit may be rejected with HTTP `429 Too Many Requests`.

## 2. Real-Life Example

Imagine an amusement park that allows 100 visitors to enter every minute. Once the limit is reached, additional visitors must wait or return later. Similarly, an API rate limiter controls incoming requests before they consume backend resources. Unlike the park, an API commonly rejects excess requests rather than automatically queuing them.

## 3. Architecture

```mermaid
flowchart TD
    C[Client] --> G[API Gateway / Rate Limiter]
    G --> R[(Rate Limit State - Redis)]
    G --> D{Within Limit?}
    D -->|Yes| B[Backend Service]
    D -->|No| E[429 Too Many Requests]
```

The limiter identifies the client, checks its quota, and atomically updates the relevant rate-limit state when applicable. Allowed requests proceed to the backend; rejected requests receive an appropriate response.

## 4. Rate Limiting Algorithms

### Fixed Window Counter

**Definition:** Counts requests in fixed time intervals, such as 100 requests per calendar minute. The counter resets at the next interval.

**When to Use:** Simple API quotas and low-cost rate limiting where short traffic bursts are acceptable.

**Pros:**
- Simple to implement.
- Low memory and computational overhead.
- Easy to distribute using atomic counters.

**Cons:**
- Boundary burst problem: 100 requests just before a window ends and 100 just after it begins can produce 200 requests in a short period.
- Does not enforce a strict rolling-window limit.

### Sliding Window

**Definition:** Measures requests over a rolling time period rather than fixed intervals. A sliding window log stores request timestamps; a sliding window counter approximates the rolling count using adjacent time buckets.

**When to Use:** APIs requiring smoother and fairer quotas across time boundaries.

**Pros:**
- Reduces the fixed-window boundary burst problem.
- Sliding logs provide precise rolling-window counts.
- Sliding counters offer a more memory-efficient approximation.

**Cons:**
- More complex than fixed windows.
- Sliding logs require additional memory and cleanup.
- Sliding counters are approximate.

### Token Bucket

**Definition:** A bucket holds tokens up to a configured capacity. Tokens replenish at a defined rate, and each accepted request consumes one or more tokens. Requests without sufficient tokens are rejected or delayed, depending on implementation.

**Example:** A bucket with capacity 20 and a refill rate of 10 tokens per second can accept a burst of 20 unit-cost requests when full, then sustain an average rate of 10 per second over time.

**When to Use:** Public APIs, bursty workloads, and applications needing controlled bursts.

**Pros:**
- Allows controlled bursts.
- Enforces a configurable long-term average rate.
- Requires relatively little state per client.

**Cons:**
- Requires correct refill and capacity configuration.
- Distributed updates need coordination.
- Allowed bursts may still overwhelm an undersized backend.

### Leaky Bucket

**Definition:** In the queue-based variant, incoming requests enter a bounded queue and are released at a controlled, typically constant rate. When the queue is full, excess requests are rejected or dropped. Meter-based variants can enforce a rate without buffering requests.

**When to Use:** Traffic shaping, background processing, and workloads requiring steady output.

**Pros:**
- Smooths traffic bursts.
- Provides predictable output throughput.
- Protects downstream services from sudden spikes.

**Cons:**
- Queueing introduces latency.
- Excess requests may be dropped when the queue fills.
- Less suitable for workloads requiring immediate burst processing.

## 5. When to Use What?

| Algorithm | Best suited for | Burst behavior | State cost |
|---|---|---|---|
| Fixed Window | Simple quotas | Boundary bursts possible | Low |
| Sliding Window Log | Strict rolling quotas | Enforces rolling limit | Higher |
| Sliding Window Counter | Efficient approximate rolling quotas | Reduces boundary bursts | Low |
| Token Bucket | Public APIs and bursty traffic | Controlled bursts | Low |
| Leaky Bucket (queue) | Steady downstream throughput | Smooths bursts | Depends on queue size |

## 6. When to Use Rate Limiting

- Public APIs and API gateways.
- Login and OTP endpoints to reduce brute-force attempts and abuse.
- Third-party API integrations with usage quotas.
- Multi-tenant applications requiring fair resource allocation.
- Expensive operations, such as AI inference or report generation.
- Protecting backend services during traffic spikes.

## 7. Pros and Cons

### Pros

- Protects backend resources from excessive traffic.
- Helps prevent API abuse and reduces resource starvation.
- Supports fair usage and subscription-based quotas.
- Helps control infrastructure costs.

### Cons

- Incorrect limits can reject legitimate traffic.
- Distributed implementations introduce coordination overhead.
- Rate limiting alone does not guarantee availability or stop all DDoS attacks.
- Request counts may not reflect actual processing costs.

## 8. Distributed Rate Limiting

When multiple API Gateway or application instances serve traffic, independent local counters may allow clients to exceed a global quota. Shared state, such as Redis, can coordinate limits across instances.

- Use keys scoped by user ID, API key, tenant, IP address, or endpoint as appropriate.
- Use atomic operations or Lua scripts to avoid race conditions during quota checks and updates.
- Configure expiration for time-based state to avoid unbounded memory growth.
- Account for Redis latency, availability, hot keys, and multi-region consistency.
- Decide whether to fail open (allow traffic) or fail closed (reject traffic) when the limiter is unavailable, based on endpoint risk.
- Local limits can be combined with global limits to reduce coordination costs.

IP-based limits can affect multiple legitimate users sharing an IP. Authenticated identities are often preferable for per-user quotas.

## 9. HTTP Response

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{"error":"Rate limit exceeded"}
```

`Retry-After` is optional; in this example it asks the client to wait 30 seconds before retrying. Clients should respect server retry guidance and avoid aggressive retries.

## 10. Rate Limiting vs Throttling vs Concurrency Limiting

| Concept | Purpose |
|---|---|
| Rate Limiting | Restricts requests over time |
| Throttling | Regulates traffic, sometimes by slowing or delaying it |
| Concurrency Limiting | Restricts simultaneous in-flight operations |

Terminology varies between platforms. These mechanisms can be combined to protect a system.

## Key Takeaways

- Rate limiting controls request frequency, not necessarily concurrent requests.
- Fixed Window is simple but allows boundary bursts.
- Sliding Window provides smoother rolling quotas.
- Token Bucket allows controlled bursts.
- Leaky Bucket smooths traffic into a steady output rate.
- Distributed rate limiting requires careful coordination and atomic updates.
- Choose limits and algorithms according to workload, resource cost, latency, and availability requirements.
- Combine rate limiting with other protections, including authentication, concurrency limits, and monitoring.

---

**20 Days of System Design — Day 06/20**

Complex Concepts. Simple Examples.

Created by Himanshu Arora | [YouTube](https://www.youtube.com/@arorahiman87)
