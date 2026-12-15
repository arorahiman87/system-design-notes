# Day 10/20 — Database Indexing

> 20 Days of System Design | Complex Concepts. Simple Examples.

## Definition

A database index is an auxiliary data structure that helps a database locate matching records efficiently without necessarily scanning every row. Indexes store search keys and information that allows the engine to locate records; the exact storage layout depends on the database engine.

## Real-life example

A library catalog maps book titles or identifiers to shelf locations. Without a catalog, a reader might inspect every shelf. With a catalog, the reader can locate the relevant shelf directly. The catalog takes space and must be updated whenever books are added, moved or removed.

## How it works

```sql
SELECT * FROM users WHERE email = 'alex@example.com';

CREATE INDEX idx_users_email ON users(email);

EXPLAIN SELECT * FROM users WHERE email = 'alex@example.com';
```

Without a suitable index, the optimizer may select a full table scan. With a suitable index, it may navigate the index and retrieve matching records. An index is not guaranteed to be used: table size, selectivity, statistics, estimated I/O and query shape influence the plan. `EXPLAIN` syntax and output vary by engine.

```mermaid
flowchart TD
    A[Application query] --> B[Parser and optimizer]
    B --> C{Execution plan}
    C --> D[Full table scan]
    C --> E[Index lookup or scan]
    E --> F[Fetch matching records if needed]
    D --> G[Return results]
    F --> G
```

## B-Tree and B+Tree indexes

### Definition

Balanced multiway trees maintain ordered keys. Many database engines use B-tree-family structures, including B+Trees, to reduce page accesses. In a typical B+Tree, internal nodes guide navigation and leaf nodes contain index entries; linked leaves support efficient range traversal.

### Example: search for key 70

```mermaid
flowchart TD
    R[Root: 30 and 60] --> L[10, 20]
    R --> M[30, 40, 50]
    R --> N[60, 70, 80, 90]
    L -. next leaf .-> M
    M -. next leaf .-> N
    N --> T[Matching key 70 and record reference]
```

For a range from 30 to 70, locate the first matching leaf entry and traverse the relevant sorted entries: 30, 40, 50, 60, 70.

```sql
CREATE INDEX idx_products_price ON products(price);
SELECT * FROM products WHERE price BETWEEN 30 AND 70 ORDER BY price;
```

### When to use

- Equality predicates, range predicates, and compatible ordering.
- Frequently queried identifiers, timestamps and prices.

### Pros

- Efficient ordered traversal; typically logarithmic tree navigation in the number of keys.
- Supports equality and range searches.
- Can avoid an explicit sort for compatible query plans.

### Cons

- Extra storage, page splits and write maintenance.
- Low-selectivity queries can still be cheaper with a sequential scan.
- SQL result order is not guaranteed without `ORDER BY`.

## Hash indexes

### Definition

A hash function maps a search key to a bucket; candidate keys are checked for equality because collisions are possible.

```mermaid
flowchart LR
    K[Key 70] --> H[Hash: key mod 4]
    H --> B[Bucket 2: 50, 70]
    B --> M[Match 70]
    M --> R[Record reference]
```

The modulo function is a teaching example, not a universal database implementation.

### When to use

Exact-match lookups when the database supports hash indexes and the workload benefits from them.

### Pros

- Expected constant-time bucket lookup under ideal hashing assumptions.
- Useful for equality predicates.

### Cons

- Collisions and uneven bucket distribution can increase work.
- Does not support ordered range traversal or sorting.
- Database-specific availability and implementation; real latency also depends on I/O and caching.

## Other index concepts

| Concept | Purpose | Caveat |
|---|---|---|
| Composite index | Index multiple columns, e.g. `(customer_id, created_at)` | Column order matters; leading-column predicates are commonly most useful, though engines have exceptions. |
| Unique index | Enforce uniqueness | NULL handling varies by engine. |
| Clustered index | Organize table storage around an index key in engines that support this model | Physical layout and terminology vary. |
| Non-clustered index | Separate index structure with row locator or key | May require additional table lookup. |
| Covering index | Supply all columns required by a particular query | Index-only access may still depend on engine visibility rules. |
| Partial / filtered index | Index only rows satisfying a predicate | Query must be compatible with the predicate; support varies. |
| Bitmap index | Represent matching rows via bitmaps in engines supporting persistent bitmap indexes | Often suited to analytical workloads; maintenance/concurrency trade-offs vary. |

```sql
CREATE INDEX idx_orders_customer_date
ON orders(customer_id, created_at);

SELECT created_at FROM orders
WHERE customer_id = 101
ORDER BY created_at;
```

## When to use indexes

- Frequent, selective filters and join keys.
- Queries that benefit from compatible sort or range access.
- Read-heavy workloads where measured query improvements justify maintenance.
- Uniqueness enforcement where appropriate.

## Pros and cons

| Pros | Cons |
|---|---|
| Faster selective reads | Additional storage |
| Fewer unnecessary record/page reads | Insert, delete and indexed-column update overhead |
| Potentially fewer sorting operations | Maintenance and planning complexity |
| Unique constraints where supported | Redundant indexes can waste resources |

## When to use what?

| Query pattern | Candidate |
|---|---|
| `email = value` | B-Tree; hash where supported and beneficial |
| `price BETWEEN a AND b` | B-Tree |
| Filter by customer and order by date | Composite B-Tree with suitable column order |
| Retrieve most rows in a small table | Sequential scan may be preferable |
| Heavy writes with rare reads | Minimal, workload-justified indexes |

## Key takeaways

- Indexes accelerate suitable reads at the cost of storage and maintenance.
- B-tree-family indexes support ordered access; hash indexes primarily support equality.
- An index existing does not mean the optimizer will use it.
- Validate plans using `EXPLAIN` and representative workloads; avoid universal performance claims.
- Index query patterns, not every column.
