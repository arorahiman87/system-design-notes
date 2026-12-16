# Day 12/20 — CAP Theorem & Eventual Consistency

> 20 Days of System Design | Complex Concepts. Simple Examples.

## Definition

The CAP Theorem states that a distributed read/write data system cannot guarantee both **linearizable consistency** and **availability** in the presence of a network partition.

| Property | Meaning |
|---|---|
| C — Consistency | Operations behave as though they act on a single logical copy of data, respecting real-time ordering. A read after a completed write must reflect that write or a later one. |
| A — Availability | Every request received by a non-failing node eventually receives a valid response; rejecting a request because of the partition sacrifices CAP availability. |
| P — Partition tolerance | The system's stated guarantees account for communication failures that prevent groups of nodes from exchanging messages. |

CAP availability is not an uptime percentage or a guarantee of a particular response time. CAP consistency is not the same as the consistency property in ACID transactions.

### Why not simply “choose any two”?

When communication fails, a distributed system must decide which guarantees to preserve for affected operations. It cannot guarantee both linearizability and availability across an arbitrary partition.

Outside a partition, CAP does not require sacrificing either property. CA is sometimes used to describe a design that assumes no partitions, not a way to bypass network failures.

## Real-life example — The last product in stock

An online store has one pair of headphones left. Two database nodes have the same inventory record. A network partition separates the nodes, but customers can still reach them independently.

```mermaid
flowchart LR
    A[Customer A] --> N1[Node A: stock 1]
    B[Customer B] --> N2[Node B: stock 1]
    N1 -. Network partition .- N2
```

The nodes cannot coordinate new updates until communication is restored.

### CP — Consistency and partition tolerance

A correctly coordinated inventory service can prevent conflicting reservations by allowing only an authoritative node or an eligible quorum to accept writes. An isolated node that cannot establish a safe operation may reject or delay it.

```mermaid
sequenceDiagram
    participant A as Customer A
    participant N1 as Authorized node
    participant N2 as Isolated node
    participant B as Customer B
    Note over N1,N2: Network partition
    A->>N1: Reserve last item
    N1-->>A: Accepted if safe to commit
    B->>N2: Reserve last item
    N2-->>B: Temporarily unavailable
```

This example assumes the authorized side can safely commit under its protocol. If neither side can establish the required coordination, both may reject writes. Strong consistency alone does not enforce inventory invariants: the application must also use a correct atomic reservation or transaction.

**When to use:** Operations needing authoritative balances, unique reservations, or strongly consistent coordination.

**Pros**
- Prevents stale results for operations covered by the linearizability guarantee.
- Supports coordination for business-critical invariants when combined with appropriate transactions or atomic operations.

**Cons**
- Some requests may fail or wait during partitions.
- Coordination can increase latency.
- Quorum placement and failover need careful design.

### AP — Availability and partition tolerance

Both functioning nodes can continue serving requests without waiting for communication to recover. Depending on the data model and operation, reads can return older versions or writes can diverge.

```mermaid
sequenceDiagram
    participant A as Customer A
    participant N1 as Node A
    participant N2 as Node B
    participant B as Customer B
    Note over N1,N2: Network partition
    A->>N1: Reserve last item
    N1-->>A: Order A accepted locally
    B->>N2: Reserve last item
    N2-->>B: Order B accepted locally
    Note over N1,N2: Conflicting reservations require reconciliation
```

In this uncoordinated example, two orders may be accepted for one physical item. AP does not inherently mean overselling: designs such as preallocated inventory quotas can preserve particular invariants without global coordination on every operation.

**When to use:** Workloads where temporary staleness or divergence is acceptable and continued operation is more important than a globally up-to-date view.

**Pros**
- Functioning nodes can continue processing requests during partitions.
- Local operations can avoid waiting for remote replicas.
- Useful for disconnected or globally distributed workloads.

**Cons**
- Stale reads and conflicting updates may occur.
- Conflict resolution and reconciliation add complexity.
- Unsuitable for some business invariants without additional safeguards.

## Eventual consistency

### Definition

Eventual consistency means that if no new updates occur, replicas eventually converge to the same value, assuming communication and replication progress recover and the system's conflict-resolution rules permit convergence.

It does not guarantee immediate visibility of writes, a fixed convergence time, or linearizable reads.

### Real-life example — Social media likes

A post initially has 100 likes on both database replicas. A user likes the post through Server A. Server A shows 101, while Server B temporarily shows 100.

| Stage | Server A | Server B |
|---|---:|---:|
| Initial state | 100 | 100 |
| After one accepted like | 101 | 100 |
| After synchronization | 101 | 101 |

```mermaid
sequenceDiagram
    participant U as User
    participant A as Server A
    participant B as Server B
    Note over A,B: Initial count = 100
    U->>A: Record unique like
    A-->>U: Accepted
    Note over A: Count = 101
    Note over B: Count = 100
    A->>B: Replicate accepted update
    Note over A,B: Both converge to 101
```

This example contains one new like. For concurrent likes, a system needs a mergeable representation or deduplicated events; merely overwriting one replica's counter with another could lose increments.

### How it works

1. A node accepts an update according to the configured consistency and durability policy.
2. The update is propagated to other replicas asynchronously.
3. Replicas may temporarily contain different versions.
4. Replication retries, repair or synchronization exchange missing updates once communication permits.
5. Conflicting updates are resolved according to the data model and application rules.
6. If updates stop and replication completes successfully, replicas converge.

### Common synchronization and conflict-resolution mechanisms

| Mechanism | Purpose | Caveat |
|---|---|---|
| Asynchronous replication | Propagate changes after local processing | Replication lag and failure handling matter |
| Read repair | Repair divergent replicas during some read operations | Does not guarantee immediate global convergence |
| Anti-entropy repair | Compare replica state and exchange missing updates | Repair intervals and bandwidth affect convergence |
| Last-write-wins | Resolve competing values with an ordering rule | May discard valid concurrent changes; clock skew can matter |
| Version vectors | Track causal relationships among versions | Can detect concurrent updates; resolution remains necessary |
| CRDTs | Merge concurrent changes using data-type-specific convergence rules | Not every business invariant is supported |
| Application reconciliation | Resolve domain-specific conflicts, such as competing reservations | Requires explicit business rules and sometimes compensating actions |

Eventual consistency does not automatically resolve business-level conflicts. Two accepted orders for one item may require cancellation, compensation or another business decision.

### When to use

- Social feeds, likes and view counts where temporary discrepancies are acceptable.
- Replicated catalogs or search indexes with defined freshness requirements.
- Distributed workloads that tolerate delayed propagation.
- Collaborative data models with suitable merge semantics.

### Pros

- Allows flexible replica propagation.
- Can improve local responsiveness and availability in suitable architectures.
- Supports distributed and intermittently connected workloads.

### Cons

- Stale reads and temporary divergence.
- Additional conflict resolution and repair complexity.
- No inherent upper bound on replication delay.
- Users might not immediately see their own writes unless stronger session guarantees are provided.

## Strong vs eventual consistency

| Feature | Strong consistency (linearizability) | Eventual consistency |
|---|---|---|
| Read behavior | Reflects latest completed write or a later one | May reflect an earlier state |
| Concurrent operations | Behave consistently with a real-time-respecting order | May diverge temporarily, then converge |
| Coordination | Often requires coordination among nodes | Can allow asynchronous propagation |
| During partitions | Some operations may become unavailable | Can support continued local operation |
| Typical use | Critical coordination or authoritative state | Feeds, non-critical counters and replicated views |

Eventual consistency is a consistency model, not an exact synonym for AP. An eventually consistent system may still reject operations for other reasons. Conversely, a system may provide different guarantees for different operations.

## Quorum basics

For a replicated dataset with N replicas, some systems use a read quorum R and write quorum W. Under appropriate assumptions, R + W > N ensures read and write quorum sets overlap. For example, N = 3, R = 2, W = 2.

Quorum overlap alone does not guarantee linearizability: handling concurrent writes, version ordering, failures, sloppy quorums and protocol details also matters. Majority-based consensus is one way to coordinate strong guarantees when enough nodes can communicate.

## CAP vs PACELC

CAP focuses on behavior during a partition. PACELC highlights an additional trade-off: if there is a Partition (P), consider Availability (A) vs Consistency (C); Else (E), consider Latency (L) vs Consistency (C).

This is a useful design heuristic, not a universal classification of database products.

## When to use what?

| Requirement | Consider |
|---|---|
| Prevent two concurrent reservations of one item | Strongly consistent atomic reservation, or another invariant-preserving design |
| Authoritative financial ledger | Appropriate transaction and consistency guarantees |
| Product view counts | Eventual consistency with safe counter merge or deduplication |
| Social post feeds | Availability-oriented reads with acceptable freshness limits |
| Read-your-own-write experience | Session consistency or authoritative read routing |
| Mixed application requirements | Choose guarantees per operation rather than for the whole application |

Do not label all SQL databases CP or all NoSQL databases AP. Guarantees depend on the database, topology, protocol, configuration and operation.

## Interview questions

1. **What does CAP actually forbid?** Guaranteeing both linearizability and full availability during arbitrary network partitions.
2. **Does eventual consistency mean all reads are always stale?** No. Reads may already be current; the model allows temporary staleness.
3. **Does eventual consistency guarantee convergence within five seconds?** No. A separate bounded-staleness guarantee would be needed.
4. **Can replication alone prevent duplicate inventory reservations?** No. Correct coordination, atomic operations or invariant-preserving allocation is necessary.
5. **Can a single application use both strong and eventual consistency?** Yes. Select guarantees per operation according to correctness, latency and availability needs.

## Key takeaways

- CAP is about the trade-off during a network partition, not an unconditional choice of any two properties.
- CP prioritizes linearizable consistency; some operations may become unavailable.
- AP prioritizes availability; temporary divergence may occur.
- Eventual consistency means convergence after updates stop and replication recovers, not instantaneous equality.
- Business invariants require explicit design beyond a replication or consistency label.
- Choose guarantees based on access patterns, correctness requirements and failure behavior.

---

**Next:** Day 13/20 — Consistent Hashing
