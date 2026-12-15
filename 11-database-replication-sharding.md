# Day 11/20 — Database Replication & Sharding

> 20 Days of System Design | Complex Concepts. Simple Examples.

## Definition

**Replication** maintains copies of data across database nodes to improve redundancy, availability and potentially read scalability.

**Sharding** horizontally partitions a logical dataset across multiple database groups so storage and workload can be distributed. Each shard may itself be replicated.

## Real-life example

Imagine a banking network. Keeping copies of the same customer records at multiple locations represents replication. Assigning different customer groups to different branches represents sharding. These are conceptual analogies, not a claim about a particular bank's architecture.

## Replication

### How it works

In a single-primary architecture, writes go to the primary. Changes are propagated to replicas through an engine-specific mechanism, such as a transaction log. Eligible reads may be routed to replicas if the application's consistency requirements allow it.

```mermaid
flowchart TD
    A[Application] -->|Writes| P[Primary: A B C D]
    P -->|Replicate changes| R1[Replica 1: A B C D]
    P -->|Replicate changes| R2[Replica 2: A B C D]
    A -->|Eligible reads| R1
    A -->|Eligible reads| R2
```

### Replication modes

| Mode | Behavior | Trade-off |
|---|---|---|
| Synchronous | Commit acknowledgment waits for the configured replica acknowledgment condition | Stronger durability under specified failures, potentially higher latency and reduced write availability |
| Asynchronous | Primary can acknowledge before replicas catch up | Lower write latency, possible stale reads and loss of acknowledged writes on failover |
| Semi-synchronous | Waits for a defined subset or stage of replica acknowledgment | Intermediate guarantees; exact behavior depends on engine/configuration |

Synchronous replication alone does not guarantee linearizable reads or zero data loss under every failure scenario.

### Failover

```mermaid
sequenceDiagram
    participant A as Application
    participant P as Primary
    participant C as Failover coordinator
    participant R as Eligible replica
    A->>P: Write request
    Note over P: Primary becomes unavailable
    C->>C: Detect failure and establish safe leadership
    C->>R: Promote eligible replica
    C-->>A: Update routing or discovery
    A->>R: New write request
    R-->>A: Response
```

Failover requires coordination and fencing or another mechanism preventing conflicting primaries. It may involve downtime, retries and data loss depending on durability and replication configuration. Recovery time objective (RTO) concerns restoration time; recovery point objective (RPO) concerns tolerable data loss measured in time.

### Other replication topologies

- **Single-leader:** One write leader per replication group; replicas follow its changes.
- **Multi-leader:** Multiple nodes accept writes; conflicting concurrent changes require coordination or resolution.
- **Leaderless:** Clients or coordinators interact with multiple replicas, often using quorum-style reads and writes. Quorum overlap alone does not guarantee linearizability in every implementation.

### When to use

- High availability and redundancy across independent failure domains.
- Read-heavy workloads with appropriate replica-read consistency.
- Geographic distribution where latency and consistency trade-offs are understood.

### Pros

- Redundancy and potential failover.
- Potential read scaling and regional read access.

### Cons

- Additional storage and operational cost.
- Replication lag, stale reads and failover complexity.
- Single-primary replication does not automatically distribute writes or partition storage.
- Replication is not a substitute for backups: accidental deletes or corruption may propagate.

## Sharding

### How it works

A shard key determines data placement according to a partitioning strategy. An application, proxy or database-native router uses the mapping to locate the appropriate shard. The routing component is logical and need not be a separate physical server.

Example range-based allocation:

| Shard | Customer IDs | Example records |
|---|---|---|
| 1 | 1–100 | A, B |
| 2 | 101–200 | C, D |
| 3 | 201–300 | E, F |

```sql
SELECT * FROM customers WHERE customer_id = 150;
```

```mermaid
flowchart TD
    A[Application: customer 150] --> R[Shard router: customer_id]
    R --> S1[Shard 1: IDs 1 to 100]
    R -->|Targeted query| S2[Shard 2: IDs 101 to 200]
    R --> S3[Shard 3: IDs 201 to 300]
    S2 -->|Matching record| R
    R -->|Response| A
```

Queries containing sufficient shard-key information can be targeted. Other queries may require scatter-gather across multiple shards. The example assumes the configured mapping shown above; SQL itself does not automatically implement this routing.

### Sharding strategies

| Strategy | How it works | Trade-off |
|---|---|---|
| Range-based | Partition ordered key ranges | Efficient range routing; skew or monotonically growing keys may cause hotspots |
| Hash-based | Hash a key and map it to a partition | Often distributes diverse keys more evenly; range queries may fan out |
| Directory-based | Consult a mapping from keys or tenants to shards | Flexible placement; mapping service must be reliable |
| Geographic | Place records according to region | Locality and residency benefits; regional load can be uneven |

### Choosing a shard key

Prefer high cardinality, balanced distribution, alignment with common queries and stable values. Evaluate both storage skew and traffic skew: a single very popular key can remain hot even with hashing. Avoid assuming that uniform data distribution guarantees uniform request distribution.

### Rebalancing

Adding or removing shards may require migrating records and updating routing metadata. Coordinate migration and concurrent writes to prevent lost or duplicated changes. Consistent hashing is covered separately on Day 13.

### When to use

- Dataset size or write throughput approaches single-node capacity.
- Workloads can be partitioned along suitable access patterns.
- Benefits justify the complexity of distributed data management.

### Pros

- Distributed storage and potential read/write throughput scaling.
- Workload isolation when partitions align with access patterns.

### Cons

- Cross-shard joins, transactions and aggregations may be more expensive.
- Hotspots, skew, migration and routing complexity.
- An unreplicated shard may become unavailable independently.

## Combined architecture: replication + sharding

Each shard stores a different portion of the logical dataset; its replicas maintain copies of that portion.

```mermaid
flowchart TD
    A[Application] --> R[Shard router]
    R --> P1
    R --> P2
    R --> P3
    subgraph S1[Shard 1]
        P1[Primary: A B] --> R11[Replica: A B]
        P1 --> R12[Replica: A B]
    end
    subgraph S2[Shard 2]
        P2[Primary: C D] --> R21[Replica: C D]
        P2 --> R22[Replica: C D]
    end
    subgraph S3[Shard 3]
        P3[Primary: E F] --> R31[Replica: E F]
        P3 --> R32[Replica: E F]
    end
```

Replication occurs within each shard group. The router targets the group containing the required data. Copies may temporarily differ while replication catches up.

## When to use what?

| Requirement | Approach |
|---|---|
| Improve redundancy and failover | Replication |
| Scale eligible reads | Read replicas, subject to consistency needs |
| Distribute storage or writes beyond one node | Sharding |
| Need both horizontal scalability and redundancy | Replicated shards |
| Recover from accidental deletion or corruption | Backups and tested point-in-time recovery, not replication alone |

## Quick comparison

| Feature | Replication | Sharding |
|---|---|---|
| Principle | Copies data | Divides data |
| Storage | Duplicate copies | Distinct logical partitions |
| Primary goal | Availability and redundancy | Horizontal scalability |
| Write scaling | Limited in single-primary groups | Can distribute writes across groups |
| Challenges | Lag, failover, consistency | Shard keys, hotspots, cross-shard operations |

## Key takeaways

- Replication copies data; sharding divides data.
- Both can coexist in the same architecture and are not exclusive to SQL or NoSQL.
- Replication lag and failover guarantees depend on configuration.
- Shard-key choice strongly influences routing efficiency and load distribution.
- Use backups, monitoring, tested recovery and failure-domain isolation alongside replication.
- Network partitions introduce consistency and availability trade-offs: covered on Day 12.
