# Day 19 — Distributed Locking

## Definition

A distributed lock coordinates access to a shared resource across independent processes or servers. Unlike a local lock, it uses a shared coordination mechanism to grant ownership to one participant at a time, subject to its failure model.

## Real-Life Example

Two customers try to book the same movie seat through different application servers. Both servers may read the seat as available before either updates it. This creates a race condition.

A shared lock for that show and seat coordinates the competing booking attempts. The database must still enforce booking integrity through an atomic conditional update or uniqueness constraint.

## How It Works

1. Identify the resource, such as a specific show and seat.
2. Attempt to acquire its lock atomically through a shared lock manager.
3. The owner checks availability and performs the protected operation.
4. Other participants wait, retry with backoff or return an appropriate failure.
5. Release the lock only if ownership is still valid.
6. A subsequent owner must recheck the resource before acting.

```mermaid
sequenceDiagram
    participant A as Server A
    participant B as Server B
    participant L as Lock Manager
    participant D as Booking Database
    A->>L: Acquire seat lock
    L-->>A: Granted
    B->>L: Acquire same lock
    L-->>B: Unavailable
    A->>D: Atomically book available seat
    D-->>A: Booking confirmed
    A->>L: Release owned lock
    B->>L: Retry acquisition
    L-->>B: Granted
    B->>D: Check seat availability
    D-->>B: Already booked
    B->>L: Release owned lock
```

## Lock Expiration and Fencing Tokens

A lease or TTL allows an abandoned lock to expire if its owner crashes. However, an expired owner might resume after a pause and attempt a stale write.

Fencing tokens address this by assigning monotonically increasing numbers to successive lock grants.

- Server A acquires token 101, then pauses until its lease expires.
- Server B acquires token 102 and performs an accepted write.
- Server A resumes and attempts a write with token 101.
- The protected resource rejects token 101 because it has already accepted token 102.

The protected resource must atomically enforce token ordering. A random ownership identifier used for safe lock release is not a fencing token.

## When to Use What

| Situation | Approach |
| --- | --- |
| Threads within one process | Local mutex |
| Protect an invariant in one database | Atomic updates, constraints or database transactions |
| Coordinate jobs across servers | Distributed lock or lease |
| Reject writes from expired lock owners | Fencing tokens enforced by the protected resource |

Redis, ZooKeeper and etcd can support distributed coordination using different mechanisms and guarantees. A basic Redis lease alone does not guarantee correctness under every failure or failover scenario.

## Pros and Cons

| Pros | Cons |
| --- | --- |
| Coordinates competing workers | Adds latency and coordination overhead |
| Reduces duplicate concurrent work | Lock contention can limit throughput |
| Leases allow recovery from abandoned locks | Expiry, network failures and stale owners require careful handling |

## Key Takeaways

- Acquire locks atomically and release only locks you own.
- Use bounded waiting and appropriately configured leases.
- Expiration alone does not prevent stale operations.
- Use fencing and authoritative database constraints where correctness matters.
- Prefer simpler atomic database operations when they satisfy the requirement.
