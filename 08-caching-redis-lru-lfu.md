# Caching, Redis, LRU & LFU

> Day 08/20 — System Design with Real-Life Examples | Interview Revision Notes

## 1. Definition

Caching stores a reusable copy of data in a faster access layer to reduce latency, repeated computation and load on the underlying system. A cache is generally not the authoritative source of data.

**Redis** is an in-memory data store commonly used as a shared application cache. It supports key-value access, multiple data structures, expiration, replication and configurable eviction policies. Redis can also be used for purposes other than caching.

## 2. Real-life example

Imagine a busy coffee shop. The barista keeps commonly used ingredients on the counter instead of visiting the storeroom for every order.

| Coffee shop | System design |
|---|---|
| Customer | Client |
| Barista | Application server |
| Counter | Cache (Redis) |
| Storeroom | Database |
| Ingredient found on counter | Cache hit |
| Ingredient fetched from storeroom | Cache miss |
| Limited counter space | Cache capacity |

## 3. How it works: Cache-aside

1. A client sends a read request to the application.
2. The application checks Redis for the requested key.
3. **Cache hit:** If a usable value exists, return it without querying the database.
4. **Cache miss:** If the key is absent or expired, query the database.
5. Store the retrieved value in Redis with an appropriate TTL, when suitable, and return the result.
6. Subsequent requests can reuse the cached value.

```mermaid
flowchart TD
    C[Client] --> A[Application server]
    A --> R[(Redis cache)]
    R --> H{Usable value found?}
    H -->|Hit| A
    H -->|Miss| A
    A -->|On miss: query| D[(Database)]
    D -->|Result| A
    A -->|On miss: populate cache| R
    A -->|Response| C
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Application
    participant R as Redis
    participant D as Database
    C->>A: Read product 42
    A->>R: GET product:42
    alt Cache hit
        R-->>A: Cached product
    else Cache miss
        R-->>A: Key absent
        A->>D: Read product 42
        D-->>A: Product data
        A->>R: SET product:42 value EX 300
        R-->>A: OK
    end
    A-->>C: Product data
```

### Redis example

```redis
SET product:42 '{"name":"Coffee","price":150}' EX 300
GET product:42
TTL product:42
DEL product:42
```

`EX 300` sets a five-minute expiration. Choose TTL according to freshness requirements and access patterns, not an arbitrary universal default.

### Cache hit ratio

**Hit ratio = cache hits / total cache lookups × 100%**

For example, 900 hits out of 1,000 lookups gives a 90% hit ratio. Monitor latency, memory, evictions and database load as well; a high hit ratio alone does not guarantee good performance.

## 4. Cache eviction policies

When a cache reaches its configured memory limit, an eviction policy determines which eligible keys to remove to make room for new data. Expiration and eviction are distinct: TTL expiration is time-based; eviction is driven by memory pressure.

### LRU — Least Recently Used

**Definition:** Evicts the item whose last access was longest ago.

**When to use:** Workloads where recently accessed data is likely to be accessed again, such as recently viewed products.

**Pros:**
- Adapts to changing access patterns.
- Exploits temporal locality.
- Straightforward conceptual implementation using a hash map and doubly linked list.

**Cons:**
- A burst of one-time accesses can displace useful hot data.
- Does not directly consider long-term popularity.

An exact textbook LRU cache can support O(1) lookup, update and eviction using a hash map and doubly linked list. Redis uses an approximate LRU implementation rather than maintaining a global exact LRU ordering.

### LFU — Least Frequently Used

**Definition:** Evicts the item with the lowest access frequency. Exact implementations need a tie-breaking rule, such as recency.

**When to use:** Workloads with relatively stable popular items, such as frequently requested catalog entries.

**Pros:**
- Retains consistently popular data.
- Better resists occasional one-time accesses than basic LRU in some workloads.

**Cons:**
- Historical popularity can become stale when access patterns change.
- Frequency tracking introduces overhead; aging or decay helps adaptation.

Redis uses approximate, probabilistic frequency counters with decay rather than exact lifetime access counts.

### LRU vs LFU example

Assume the cache holds three equal-sized items and a new item must be inserted. Each row describes the same initial state for both policies.

| Item | Last accessed | Illustrative access count |
|---|---|---:|
| Coffee | 10 minutes ago | 20 |
| Milk | 2 minutes ago | 15 |
| Chocolate | 1 minute ago | 2 |

- **LRU evicts Coffee:** it was accessed least recently.
- **LFU evicts Chocolate:** it has the lowest access frequency.

Actual Redis eviction candidates and frequency estimates may differ from this simplified example.

### Common Redis memory policies

| Policy | Behavior |
|---|---|
| `allkeys-lru` | Approximate LRU across all keys |
| `allkeys-lfu` | Approximate LFU across all keys |
| `volatile-lru` | Approximate LRU among keys with expiration |
| `volatile-lfu` | Approximate LFU among keys with expiration |
| `volatile-ttl` | Prefer eligible keys with shorter remaining TTL |
| `allkeys-random` | Evict random keys |
| `volatile-random` | Evict random keys with expiration |
| `noeviction` | Do not evict keys; memory-growing commands can fail at the limit |

With volatile policies, if no eligible expiring keys exist, memory-growing commands can fail rather than evict non-expiring keys.

## 5. Cache update strategies

| Strategy | How it works | Main trade-off |
|---|---|---|
| Cache-aside | Application loads cache on misses and manages invalidation | Simple and flexible; misses and stale-data races must be handled |
| Read-through | Cache abstraction loads from source on misses | Simplifies application reads; requires loader integration |
| Write-through | Writes synchronously update the underlying store and cache through a coordinated path | Improved freshness when correctly coordinated; higher write latency |
| Write-behind | Cache or write buffer accepts writes before asynchronous persistence | Lower perceived write latency; durability and consistency risks |

For cache-aside writes, a common approach is to update the database and then invalidate the cached key. Concurrent reads and failures can still produce stale values; use appropriate versioning, reliable invalidation or stronger coordination where required.

## 6. When to use

- Read-heavy applications with repeated queries.
- Expensive database queries or computation results.
- Product catalogs and frequently accessed reference data.
- Shared cached data across multiple application instances.
- Data with acceptable, explicitly defined freshness bounds.

Avoid unnecessary caching for rarely repeated requests, highly volatile data with strict freshness requirements, or cases where cache overhead outweighs the benefit.

## 7. Pros

- Lower read latency for cache hits.
- Reduced database queries and backend load.
- Better throughput for suitable workloads.
- Reuse of expensive computation results.
- Shared cache across application instances when using Redis.

## 8. Cons and common failure modes

| Problem | Meaning | Typical mitigation |
|---|---|---|
| Stale data | Cached value no longer reflects source | TTL, invalidation, versioning |
| Cache stampede | Many requests miss the same hot key simultaneously | Request coalescing, per-key coordination, early refresh |
| Cache penetration | Repeated lookups for nonexistent data reach the database | Short-lived negative caching, suitable filters |
| Cache avalanche | Many keys expire together or cache becomes unavailable | TTL jitter, resilience, controlled fallback |
| Hot key | One key receives disproportionate traffic | Local caching, suitable replication or key design |
| Memory pressure | Cache reaches its capacity | Memory limits, eviction policy and monitoring |
| Cache outage | Fallback traffic can overload the database | Timeouts, circuit breakers, rate limits and load shedding |

Redis adds infrastructure, network overhead and operational complexity. A cache miss may be slower than a direct database read. Protect sensitive cached data with appropriate access controls and retention policies.

## 9. When to use what?

| Requirement | Preferred starting point |
|---|---|
| Frequently changing hot items | LRU |
| Relatively stable popularity | LFU with decay |
| Repeated reads with application-managed cache | Cache-aside |
| Bounded staleness | TTL plus suitable invalidation |
| Shared cache across application replicas | Redis or another distributed cache |
| Very low latency within one process | Local in-memory cache |
| Static assets delivered to geographically distributed users | CDN |
| Strictly authoritative business data | Database or other authoritative store; cache only with suitable consistency guarantees |

A CDN and an application cache can coexist: the CDN caches eligible content near users, while Redis can cache application data near backend services.

## 10. Key takeaways

- Caching trades additional memory and consistency complexity for faster repeated access.
- Redis is a common cache technology, not a synonym for caching.
- A hit serves a usable cached value; a miss requires a fallback or source lookup.
- LRU prioritizes recency; LFU prioritizes frequency.
- Redis implements approximate LRU/LFU; LFU uses decaying frequency estimates.
- TTL controls expiration; eviction handles memory pressure.
- Plan cache invalidation, failure handling and monitoring before production deployment.
- Choose policies according to measured workload behavior rather than assuming one algorithm always wins.

---
*Complex Concepts. Simple Examples.*
