# Day 15 — Bloom Filters

## 1. Definition

A Bloom Filter is a space-efficient probabilistic data structure used to test whether an element belongs to a set. It can return two results:

- **Definitely absent:** The element has not been inserted into the filter.
- **Possibly present:** The element may have been inserted, but a false positive is possible.

A standard Bloom Filter does not produce false negatives for successfully inserted elements, assuming it is correctly maintained and queried using the same hash functions. It does not store the original elements or provide their associated values.

## 2. Real-Life Example

Imagine a registration service that checks whether a username already exists among millions of accounts. A Bloom Filter containing registered usernames can reject unnecessary existence lookups before they reach the database.

If the filter reports that a username is definitely absent, the application can skip a separate existence lookup, provided the filter is up to date. If it reports a possible match, the database can verify the username.

The database must still enforce username uniqueness when creating an account. A Bloom Filter cannot prevent race conditions between concurrent registrations.

## 3. How It Works

A Bloom Filter contains:

- A bit array of size **m**, initially set to zero.
- **k** hash functions that map each element to positions in the bit array.

### Insertion

1. Pass the element through the hash functions.
2. Map each hash output to a valid bit position.
3. Set the corresponding bits to one.
4. Leave all other bits unchanged.

### Membership check

1. Pass the queried element through the same hash functions.
2. Inspect the corresponding bit positions.
3. If at least one bit is zero, return definitely absent.
4. If all corresponding bits are one, return possibly present.

Membership checks do not modify the bit array.

## 4. Example: Eight-Bit Bloom Filter

Assume an array with eight bits and three hash functions. The following hash positions are deliberately chosen for illustration rather than calculated using a specific hash algorithm.

### Initial state

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

### Insert alex

The three hash functions map alex to positions 1, 4 and 6. Set those bits to one.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Bit | 0 | 1 | 0 | 0 | 1 | 0 | 1 | 0 |

```mermaid
flowchart TD
    U[Username: alex] --> H1[Hash 1]
    U --> H2[Hash 2]
    U --> H3[Hash 3]
    H1 --> B1[Set bit 1]
    H2 --> B4[Set bit 4]
    H3 --> B6[Set bit 6]
    B1 --> BF[Updated Bloom Filter]
    B4 --> BF
    B6 --> BF
```

### Check usernames

| Username | Hash positions | Corresponding bits | Filter result |
| --- | --- | --- | --- |
| alex | 1, 4, 6 | 1, 1, 1 | Possibly present; actually inserted |
| sam | 1, 3, 6 | 1, 0, 1 | Definitely absent |
| mike | 4, 6, 1 | 1, 1, 1 | Possibly present; false positive |

Although mike was never inserted, all of its required positions were already set by alex. This demonstrates a false positive.

The filter remains unchanged during all three membership checks.

## 5. False Positives and False Negatives

| Result | Possible in a standard, correctly maintained Bloom Filter? | Explanation |
| --- | --- | --- |
| True positive | Yes | An inserted element is reported as possibly present. |
| True negative | Yes | An absent element maps to at least one zero bit. |
| False positive | Yes | An absent element maps only to bits already set by other elements. |
| False negative | No | All required bits were set during insertion and remain set. |

The no-false-negative property applies to the set actually inserted into the filter. A stale filter that missed database insertions may incorrectly report existing database records as absent.

## 6. System Design Architecture

A Bloom Filter can act as a fast membership pre-check before an expensive storage lookup.

```mermaid
flowchart TD
    U[Existence Lookup] --> A[Application Service]
    A --> BF[Bloom Filter]
    BF --> D{All required bits set?}
    D -->|No| N[Skip existence lookup if filter is current]
    D -->|Yes| DB[(Database)]
    DB --> R[Return authoritative result]
```

For username registration, the database remains the source of truth. For storage engines, filters can help avoid reading files or blocks that cannot contain the requested key.

### Keeping the filter consistent

- Populate the filter from authoritative data before using negative results to bypass lookups.
- Ensure new insertions become visible in the filter before trusting negative results for them, or fall back to authoritative checks during synchronization gaps.
- Account for concurrent updates, restarts and incomplete rebuilds.
- Rebuild or replace the filter when its expected capacity is exceeded or membership changes significantly.
- Do not rely on asynchronous synchronization alone when a stale negative can cause an incorrect business decision.

## 7. Space, Accuracy and Performance

The main design parameters are:

| Parameter | Meaning |
| --- | --- |
| n | Expected number of inserted elements |
| m | Number of bits in the array |
| k | Number of hash functions |
| p | Target false-positive probability |

With approximately uniform, independent hashing, the estimated false-positive probability is:

**p ≈ (1 − e^(−kn/m))^k**

For a target probability p and expected element count n, a common sizing approximation is:

**m ≈ −n × ln(p) / (ln(2))²**

**k ≈ (m/n) × ln(2)**

Round the number of hash functions to an appropriate positive integer.

For example, a filter for one million elements with a target false-positive probability of 1% requires roughly 9.59 million bits (1.20 MB of raw bit-array storage) and approximately seven hash functions. This excludes implementation overhead and is a probabilistic estimate, not a guaranteed observed error rate.

### Complexity

| Operation | Complexity |
| --- | --- |
| Insert | O(k) bit operations, plus hashing cost |
| Membership check | O(k) bit operations, plus hashing cost |
| Raw storage | O(m) bits |

More bits generally reduce the false-positive probability when other parameters are fixed. Too many hash functions can cause excessive bit saturation and increase cost. Inserting more elements than planned also increases the false-positive probability.

## 8. When to Use

- Avoiding unnecessary disk or database lookups for missing keys.
- Checking whether an item may exist in a very large set.
- Reducing cache penetration caused by requests for nonexistent keys, when filter freshness can be maintained.
- Avoiding unnecessary reads of sorted storage files in LSM-tree-based storage engines.
- Pre-filtering candidate duplicates before an authoritative verification step.
- URL discovery workflows where a small chance of incorrectly skipping an unseen item is acceptable, or where probable matches are verified.

## 9. Pros and Cons

| Pros | Cons |
| --- | --- |
| Memory-efficient membership testing | False positives are possible |
| Fast insertion and membership checks | Cannot retrieve original elements or values |
| Avoids many negative storage lookups | Standard Bloom Filters do not directly support safe deletion |
| No false negatives for correctly inserted elements | Requires capacity and error-rate planning |
| Useful for large datasets | Stale filters can yield incorrect negative conclusions about external data |

## 10. When to Use What

| Requirement | Recommended approach |
| --- | --- |
| Memory-efficient approximate membership with no false negatives for inserted elements | Standard Bloom Filter |
| Approximate membership with controlled deletions | Counting Bloom Filter or Cuckoo Filter, with appropriate update semantics |
| Grow beyond an initially estimated set size | Scalable Bloom Filter or managed filter rebuild |
| Exact in-memory membership | Hash set |
| Retrieve records, support queries or enforce uniqueness | Database and appropriate indexes or constraints |
| Retrieve frequently accessed values | Cache or key-value store |

### Bloom Filter vs Hash Set

A hash set stores elements or keys and resolves collisions to provide exact membership. A Bloom Filter stores compact membership information and trades exact positive answers for lower memory usage in suitable workloads.

### Bloom Filter vs Cache

A Bloom Filter tells whether an element is definitely absent or possibly present. A cache stores values that can be returned directly. A Bloom Filter can complement a cache, but it is not a replacement for one.

### Why standard Bloom Filters cannot safely delete elements

Multiple elements may share bit positions. Clearing the bits associated with one element can erase membership information needed by another element, introducing false negatives. Counting Bloom Filters use counters in place of individual bits to support controlled removal, provided insertions and deletions are tracked correctly and counters do not overflow.

## 11. Key Takeaways

- A Bloom Filter is a probabilistic membership test, not a database, cache or exact set.
- One zero bit means definite absence; all required bits set to one means possible presence.
- False positives are possible; false negatives are not possible for successfully inserted elements in a correctly maintained standard filter.
- Positive results require authoritative verification when exact correctness matters.
- The bit array must be sized for expected membership and an acceptable false-positive probability.
- A standard Bloom Filter does not support safe arbitrary deletion.
- In distributed systems, keeping the filter synchronized with authoritative data is essential before relying on negative results.
