# Day 13/20 — Consistent Hashing

> 20 Days of System Design | Complex Concepts. Simple Examples.

## Definition

Consistent hashing is a technique for mapping keys to a changing set of nodes so that adding or removing a node changes the assignment of only a subset of keys, rather than remapping most of the dataset.

It is commonly used for distributed caches, data partitioning, and key-based request routing.

## Real-life example: Delivery warehouses

Imagine assigning packages to three warehouses using:

```text
warehouse = hash(package_id) % number_of_warehouses
```

For a simplified example, use the package ID itself as the hash value.

| Package | With 3 warehouses | With 4 warehouses |
|---|---:|---:|
| 101 | W2 | W1 |
| 102 | W0 | W2 |
| 103 | W1 | W3 |
| 104 | W2 | W0 |
| 105 | W0 | W1 |
| 106 | W1 | W2 |

All six assignments change in this particular dataset. With uniformly distributed hashes, changing the modulus from N to N+1 remaps approximately N/(N+1) of the keys when existing bucket labels remain fixed. This creates cache misses, backend load, or expensive data migration.

## How consistent hashing works

1. Choose a stable, deterministic hash function and a fixed hash space.
2. Map each server identifier into that hash space.
3. Map each data key using the same hash space.
4. Find the first server position equal to or greater than the key's hash, moving clockwise.
5. If the key is beyond the last server, wrap around to the first server.
6. Route the request to that server.

The ring is a logical, circular ordering, not a physical network topology.

### Example: hash ring from 0 to 99

| Server | Hash position | Owned interval |
|---|---:|---|
| S1 | 10 | (80, 10], wrapping through zero |
| S2 | 45 | (10, 45] |
| S3 | 80 | (45, 80] |

```mermaid
flowchart LR
    A["S1 at 10"] --> B["S2 at 45"]
    B --> C["S3 at 80"]
    C -->|"Wrap through 99 and 0"| A
    K["Key at 35"] -->|"First clockwise server"| B
```

| Key | Hash | Owner |
|---|---:|---|
| K1 | 5 | S1 |
| K2 | 20 | S2 |
| K3 | 35 | S2 |
| K4 | 60 | S3 |
| K5 | 70 | S3 |
| K6 | 90 | S1 (wraparound) |

## Adding and removing servers

### Add S4 at position 30

Only the interval (10, 30] changes ownership from S2 to S4. In the example, only K2 moves; all other keys remain assigned to their existing nodes.

```mermaid
flowchart LR
    A["S1: 10"] --> D["S4: 30"]
    D --> B["S2: 45"]
    B --> C["S3: 80"]
    C -->|"Wraparound"| A
    K["K2: 20"] --> D
```

### Remove S2 at position 45

Starting with the four-server ring, the interval (30, 45] is reassigned to S3. Only K3 changes ownership in this example.

| Key | Initial | After adding S4 | After removing S2 |
|---|---|---|---|
| K1 | S1 | S1 | S1 |
| K2 | S2 | S4 | S4 |
| K3 | S2 | S2 | S3 |
| K4 | S3 | S3 | S3 |
| K5 | S3 | S3 | S3 |
| K6 | S1 | S1 | S1 |

For equally weighted servers with sufficiently balanced partitions and uniform key hashes, the expected fraction reassigned when adding one server is about 1/(N+1); removing one server from N servers reassigns about 1/N. Actual fractions depend on token placement and workload.

Key ownership changes are not the same as physical data migration. A cache can refill from the origin after a miss; a persistent store needs a safe migration or replica recovery protocol.

## Virtual nodes (vnodes)

### Why are they needed?

If physical servers each have only one hash position, random placement can give one server a much larger interval than another. Uniform key hashing then produces uneven key ownership.

Instead of hashing a physical server identifier just once, generate several distinct logical identifiers and hash each one separately.

| Physical server | Virtual node identities |
|---|---|
| A | A1, A2, A3 |
| B | B1, B2, B3 |
| C | C1, C2, C3 |

These nine positions represent only three physical servers. A virtual node is a logical routing entry, not a new computer, VM, process, or copy of the data.

### Example: How a key finds B2

The following positions are chosen for easy explanation, not actual hash function outputs:

| Virtual node | Position | Physical server |
|---|---:|---|
| A1 | 10 | A |
| B1 | 20 | B |
| C1 | 30 | C |
| A2 | 40 | A |
| B2 | 50 | B |
| C2 | 60 | C |
| A3 | 70 | A |
| B3 | 80 | B |
| C3 | 90 | C |

Suppose hash("user:101") = 43.

- The client or routing layer computes the key's hash.
- It searches the sorted token positions for the first position >= 43.
- It finds B2 at 50.
- The ring's metadata maps B2 to physical Server B.
- The request is sent to Server B, which processes the key.

```mermaid
flowchart TD
    U["GET user:101"] --> H["Stable hash function: 43"]
    H --> R["Ring lookup: first token >= 43"]
    R --> V["B2: position 50"]
    V --> P["Physical Server B"]
    P --> O["Return value"]
    B1["B1: position 20"] -. "Same owner" .-> P
    B3["B3: position 80"] -. "Same owner" .-> P
```

The key does not decide where it goes. The routing layer maintains the token-to-server mapping and performs the lookup.

Same key + same hash function + same ring configuration = same destination.

### Benefits of virtual nodes

- A physical server owns several smaller intervals rather than one large interval.
- More independent token positions tend to reduce variance in key distribution.
- Weighted token counts can represent different server capacities.
- Membership changes can distribute reassigned ranges among multiple physical servers.

Virtual nodes cannot guarantee perfectly equal workload. Hot keys, variable item sizes, uneven traffic and small token counts can still create hotspots. Virtual nodes are not replication.

## Practical implementation: Python

This runnable example uses SHA-256 rather than Python's built-in hash(), which may be randomized between processes. The implementation is illustrative and in-memory; it does not migrate actual data.

```python
from bisect import bisect_left
from hashlib import sha256


def stable_hash(value: str) -> int:
    return int.from_bytes(sha256(value.encode("utf-8")).digest(), "big")


class ConsistentHashRing:
    def __init__(self, servers=(), virtual_nodes=100):
        if virtual_nodes < 1:
            raise ValueError("virtual_nodes must be positive")
        self.virtual_nodes = virtual_nodes
        self.servers = set(servers)
        self._rebuild()

    def _rebuild(self):
        entries = []
        for server in sorted(self.servers):
            for replica in range(self.virtual_nodes):
                token = stable_hash(f"{server}:{replica}")
                entries.append((token, server))
        entries.sort()
        # A production implementation needs a deterministic collision policy.
        if len({token for token, _ in entries}) != len(entries):
            raise ValueError("Token collision")
        self.tokens = [token for token, _ in entries]
        self.owners = [owner for _, owner in entries]

    def add_server(self, server):
        self.servers.add(server)
        self._rebuild()

    def remove_server(self, server):
        self.servers.discard(server)
        self._rebuild()

    def locate(self, key):
        if not self.tokens:
            raise RuntimeError("No servers available")
        index = bisect_left(self.tokens, stable_hash(key))
        return self.owners[index % len(self.tokens)]


ring = ConsistentHashRing(["A", "B", "C"])
keys = [f"user:{i}" for i in range(10000)]
before = {key: ring.locate(key) for key in keys}

ring.add_server("D")
after = {key: ring.locate(key) for key in keys}
moved = sum(before[key] != after[key] for key in keys)

print(f"Remapped keys: {moved} / {len(keys)}")
assert all(after[k] == "D" for k in keys if before[k] != after[k])

ring.remove_server("D")
assert all(ring.locate(k) == before[k] for k in keys)
```

For M token positions, binary search lookup is O(log M), with O(M) token metadata. This example rebuilds and sorts the ring in O(M log M) time when membership changes. Production systems can use other structures and incremental updates.

## Where the routing layer lives

```mermaid
flowchart TD
    C[Client request] --> A[Application or routing client]
    M[Membership and token metadata] --> A
    A --> H[Compute hash and find owner]
    H --> S1[Cache Server A]
    H --> S2[Cache Server B]
    H --> S3[Cache Server C]
    S1 -->|"On cache miss"| DB[Origin database]
    S2 -->|"On cache miss"| DB
    S3 -->|"On cache miss"| DB
```

The routing logic may run in the application client, a proxy, a database-native coordinator, or another service. It does not require a central routing server. All participants must use compatible token metadata and hash functions; stale membership views can temporarily disagree.

## Consistent hashing vs alternatives

| Strategy | Membership changes | Strength | Limitation |
|---|---|---|---|
| Modulo hashing | Many keys remap | Simple O(1) calculation | Expensive remapping when N changes |
| Consistent hash ring | Affected intervals remap | Efficient membership changes and weighted tokens | Ring metadata, skew and migration complexity |
| Rendezvous (highest-random-weight) hashing | Keys affected by changed winner remap | Simple conceptual mapping, no ring required | Naive lookup evaluates every eligible node |
| Fixed logical partitions | Reassign partition ownership | Predictable migration units | Partition count and balancing policy matter |

## When to use

- Elastic distributed caches and memcached-style client routing.
- Key-based distributed data placement.
- Stateful request routing when affinity matters and membership changes.
- Workloads where remapping many keys would be costly.

## Pros

- Reduces unnecessary key reassignment.
- Facilitates horizontal scaling.
- Enables stable routing without a per-key directory.
- Virtual nodes improve expected distribution and support weighting.

## Cons

- Requires consistent membership metadata.
- Token placement may be uneven.
- Hot keys can overload a single owner even with virtual nodes.
- Rebalancing, failover and data migration require additional mechanisms.
- More virtual nodes increase metadata and maintenance overhead.

## When to use what?

| Situation | Consider |
|---|---|
| Fixed server count and simple distribution | Modulo hashing |
| Frequently adding/removing cache nodes | Consistent hashing or rendezvous hashing |
| Different server capacities | Weighted virtual nodes or weighted rendezvous hashing |
| Hot read key | Replication, local caching or request coalescing |
| Persistent distributed storage | Placement algorithm plus migration, replication and recovery |
| Need ordered range scans | Range partitioning or a separate suitable index |

## Interview questions

1. **Why not just use hash(key) % N?** Changing N affects many assignments, increasing migration and cache misses.
2. **What is a virtual node?** A logical hash-ring position that maps to a physical server.
3. **How does a key choose B2?** Hash the key, binary-search the next clockwise token, and resolve that token's physical owner.
4. **Do virtual nodes duplicate data?** No. Replication is a separate feature.
5. **What happens when a server fails?** Its affected tokens can be removed or bypassed according to the membership policy; ownership shifts, and data may need to be recovered from replicas or the source.
6. **Does consistent hashing guarantee equal load?** No. It improves expected distribution but does not eliminate hotspots.
7. **Is Redis Cluster a traditional consistent hash ring?** No. It uses a fixed hash-slot space with slots assigned to nodes; redistribution is achieved by moving slot ownership.

## Key takeaways

- Consistent hashing minimizes remapping when membership changes.
- Hash both nodes and keys into a fixed circular hash space.
- Find the first clockwise node, wrapping around if needed.
- Virtual nodes are multiple logical positions pointing to the same physical server.
- Adding more virtual positions improves expected balance, not guaranteed equality.
- Routing, replication and physical data migration are separate responsibilities.
- Use deterministic hashes and consistent membership information.

---

**Next:** Day 14/20 — Message Queues
