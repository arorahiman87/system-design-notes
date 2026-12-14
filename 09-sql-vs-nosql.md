# Day 09 — SQL vs NoSQL

> 20 Days of System Design | Interview Revision Notes

## Definition

**SQL databases** commonly refer to relational database management systems that store data in tables and use Structured Query Language (SQL) to query and modify it. Relationships are represented through keys and constraints.

**NoSQL databases** are a family of databases that use non-relational data models, such as documents, key-value pairs, wide-column stores and graphs. Their query interfaces, consistency guarantees and transaction support vary by product.

## Real-Life Example

Consider an e-commerce platform:

- Orders, payments and customer relationships may fit a relational database because of constraints, joins and transactional requirements.
- A product catalog with different attributes for clothing, electronics and furniture may fit a document database.
- User sessions may fit a key-value store with expiration support.

A platform can use one database or combine several when the benefits justify the operational complexity.

## SQL Databases

### How It Works

Consider these related tables:

**Customers**

| id (PK) | name |
|---|---|
| 101 | Alex |
| 102 | Sam |

**Orders**

| id (PK) | user_id (FK) | amount |
|---|---|---:|
| 501 | 101 | 1200 |
| 502 | 102 | 800 |

**Payments**

| id (PK) | order_id (FK) | status |
|---|---|---|
| 901 | 501 | Paid |
| 902 | 502 | Pending |

PK = Primary Key; FK = Foreign Key.

Retrieve orders for customer 101:

```sql
SELECT *
FROM orders
WHERE user_id = 101;
```

A typical relational query lifecycle:

1. The application submits the query.
2. The parser checks syntax and builds an internal representation; semantic analysis resolves references and types.
3. The optimizer chooses an execution plan based on available access paths, statistics and estimated costs.
4. The execution engine performs the plan, using indexes or scans as appropriate.
5. The database returns matching records to the application.

```mermaid
flowchart TD
    A[Application] --> B[SQL parser and semantic analysis]
    B --> C[Query optimizer]
    C --> D[Execution engine]
    D --> E{Selected access path}
    E --> F[Index scan]
    E --> G[Table scan]
    F --> H[Matching rows]
    G --> H
    H --> A
```

Exact stages and terminology vary between database engines. An index is not necessarily the best plan for every query.

### Relationships and JOINs

```sql
SELECT c.name, o.id AS order_id, p.status
FROM customers c
JOIN orders o ON o.user_id = c.id
JOIN payments p ON p.order_id = o.id
WHERE c.id = 101;
```

This returns related customer, order and payment information. Foreign key constraints can enforce referential integrity.

### ACID Transactions

| Property | Meaning |
|---|---|
| Atomicity | All operations in a transaction succeed together or are rolled back. |
| Consistency | A valid transaction preserves declared database invariants and constraints. |
| Isolation | Concurrent transactions interact according to the selected isolation level. |
| Durability | Committed changes survive failures within the configured durability guarantees. |

ACID consistency is different from CAP consistency. NoSQL databases can also support ACID transactions, depending on the product and operation scope.

### When to Use

- Relational data with important integrity constraints.
- Complex joins, reporting and ad hoc queries.
- Financial records, order processing and inventory transactions.

### Pros

- Mature query languages and tooling.
- Expressive joins and aggregation.
- Strong support for transactions and integrity constraints.

### Cons

- Schema changes may require coordinated migrations.
- Expensive joins and poorly designed queries can become bottlenecks.
- Distributed writes and cross-shard transactions can add complexity.

Examples: PostgreSQL, MySQL, SQL Server, Oracle Database.

## NoSQL Databases

### Common Data Models

| Model | Examples | Typical use cases |
|---|---|---|
| Document | MongoDB, Couchbase | Catalogs, content, profiles |
| Key-value | Redis, DynamoDB | Sessions, caching, lookup by key |
| Wide-column | Cassandra, HBase | High-volume writes, partition-oriented queries |
| Graph | Neo4j | Relationship traversal, recommendations, fraud analysis |

Some products support multiple models. Choose based on actual access patterns, not the category alone.

### How It Works — Document Database Example

MongoDB stores BSON documents, represented here as JSON-like records:

```json
{
  "order_id": 501,
  "user_id": 101,
  "amount": 1200,
  "status": "Paid"
}
```

Another document may have an additional field, such as `coupon`, when permitted by schema validation rules. Flexible schema does not mean absence of data modeling or validation.

Retrieve orders for customer 101 in the MongoDB shell:

```javascript
db.orders.find({ user_id: 101 })
```

### Sharded Deployment — Query Routing

Assume an illustrative MongoDB deployment with a range-based shard key of `{ user_id: 1 }`, and the range containing user 101 assigned to Shard 2.

1. The application sends its query to the `mongos` query router.
2. The router uses shard metadata to target the relevant shard when possible.
3. The shard's local database engine plans and executes the query using indexes or scans.
4. Results return through the router to the application.

```mermaid
flowchart TD
    A[Application] --> B[mongos query router]
    M[Config servers: shard metadata] -.-> B
    B -.-> S1[Shard 1]
    B --> S2[Shard 2: user 101]
    B -.-> S3[Shard 3]
    S2 --> E[Local query planner and execution]
    E --> R[Matching documents]
    R --> B
    B --> A
```

Queries lacking suitable shard-key information may require scatter-gather across multiple shards. Shard placement can change as data is balanced. A non-sharded deployment does not require this routing layer.

### Replication vs Sharding

- **Replication:** Maintains copies of data across nodes to improve redundancy and availability.
- **Sharding:** Distributes different portions of data across nodes to increase capacity and distribute workload.

A MongoDB shard can be backed by a replica set. Failover requires an eligible election majority and may interrupt operations temporarily.

Both relational and non-relational databases can use replication and sharding. Detailed coverage: Day 11.

### When to Use

- Flexible or evolving document structures.
- Key-based or partition-oriented access patterns.
- Graph traversal or other specialized data models.
- Distributed workloads where the chosen database's guarantees match requirements.

### Pros

- Data models tailored to particular workloads.
- Flexible schemas in many document databases.
- Distributed scaling features in many products.
- Embedding related data can reduce the need for separate reads.

### Cons

- Denormalized data may introduce duplication and update complexity.
- Query flexibility and join support vary across products.
- Transaction scope and consistency guarantees require careful evaluation.
- Poor shard-key selection can create hot partitions or expensive scatter-gather queries.

## SQL vs NoSQL — Comparison

| Feature | SQL | NoSQL |
|---|---|---|
| Data model | Relational tables | Document, key-value, wide-column, graph, etc. |
| Schema | Typically predefined | Varies; often flexible in document stores |
| Relationships | Joins and foreign keys | Embedding, references, graph edges or product-specific joins |
| Query interface | SQL | Product-specific APIs and query languages; some support SQL-like queries |
| Transactions | Mature ACID support | Varies by database and operation scope |
| Scaling | Vertical and horizontal | Vertical and horizontal |
| Consistency | Depends on engine, topology and configuration | Depends on engine, topology and configuration |
| Typical strengths | Relational integrity and complex queries | Specialized access patterns and flexible data models |

Neither category is universally faster or more scalable. Performance depends on workload, indexes, data model, hardware and deployment architecture.

## CAP Theorem — Distributed Database Trade-offs

CAP describes guarantees during a network partition:

- **Consistency (C):** Operations observe a single up-to-date logical copy of data (linearizability in the CAP model).
- **Availability (A):** Every request received by a non-failing node receives a non-error response, without a fixed latency guarantee.
- **Partition Tolerance (P):** The system continues operating despite communication failures between groups of nodes.

```mermaid
flowchart TD
    P[Network partition] --> T{Trade-off during partition}
    T --> C[Prioritize consistency: some requests may fail or wait]
    T --> A[Prioritize availability: some reads may be stale or writes may conflict]
```

During a partition, a distributed system cannot guarantee both linearizable consistency and full availability. The trade-off can vary by operation and configuration. Do not assume SQL = CP or NoSQL = AP. CAP does not mean simply choosing any two properties under all conditions.

Eventual consistency means replicas converge if updates cease and communication and replication recover, subject to the system's guarantees. Detailed coverage: Day 12.

## When to Use What?

| Requirement | Consider |
|---|---|
| Orders and payments with relational constraints | Relational database |
| Product catalog with varying attributes | Document database or relational database with JSON support |
| Session lookup with expiration | Key-value store |
| High-volume partition-oriented event data | Wide-column or another suitable distributed store |
| Relationship-heavy traversal | Graph database |
| Complex reporting and ad hoc joins | Relational database or analytical database |

Start with the simplest database that satisfies the workload. Add a second database only when there is a clear benefit; multiple databases introduce synchronization, failure handling and operational costs.

## Key Takeaways

- SQL and NoSQL differ primarily in data models and query interfaces, not simply speed or scale.
- SQL query execution involves parsing, planning and execution; NoSQL engines also perform query processing.
- Flexible schema still requires thoughtful data modeling.
- Indexes, replication, sharding and transactions are not exclusive to one database category.
- Evaluate access patterns, relationships, transaction boundaries, consistency requirements, operational complexity and expected growth before selecting a database.
- Understand CAP trade-offs for distributed deployments rather than assigning fixed CAP labels to SQL and NoSQL.

---

**Series:** 20 Days of System Design | **Next:** Day 10 — Database Indexing
