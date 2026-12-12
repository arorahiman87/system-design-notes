# Day 07 — CDN (Content Delivery Network)

> 20 Days of System Design | Complex Concepts. Simple Examples.

## Definition

A Content Delivery Network (CDN) is a geographically distributed network of servers that delivers content to users from suitable edge locations. It can cache eligible content closer to users, reducing latency, bandwidth consumption at the origin, and origin server load.

- **Origin server:** The authoritative source of content, such as an application server or object storage.
- **Edge server:** A CDN server that handles requests and may cache content near users.
- **Point of Presence (PoP):** A network location hosting CDN infrastructure.
- **Cache hit:** A requested object can be served from the cache without an upstream fetch.
- **Cache miss:** A requested object is unavailable in the cache and must be fetched upstream.

## Real-Life Example

Imagine an online retailer with one central warehouse. Shipping every order from that warehouse increases delivery time and creates a bottleneck. Regional warehouses stock popular products, allowing nearby customers to receive orders faster.

| Real-world component | CDN equivalent |
|---|---|
| Central warehouse | Origin server |
| Regional warehouse | CDN edge location |
| Product | Cacheable content |
| Product available locally | Cache hit |
| Product unavailable locally | Cache miss |

A large game launch is another example: distributing cacheable game files through regional edge servers can reduce repeated downloads from the origin. This is an illustrative scenario, not a claim about a particular game's infrastructure.

## How It Works

1. A client requests a resource, such as an image, video segment or game file.
2. The CDN directs the client to a suitable edge location using mechanisms such as DNS-based routing or anycast, depending on the provider.
3. The edge checks its cache using the configured cache key and freshness rules.
4. On a **cache hit**, the edge serves the cached resource directly.
5. On a **cache miss**, the edge requests the resource from an upstream cache or the origin, returns it to the client, and may cache it if eligible.
6. Subsequent requests for the same cacheable resource can be served from the edge while it remains fresh.

Routing is not necessarily based on geographic distance alone; network latency, health, capacity and provider configuration can also influence selection.

## Architecture

```mermaid
flowchart TD
    U[Global users] --> R[CDN routing]
    R --> A[Edge server - Region A]
    R --> B[Edge server - Region B]
    R --> C[Edge server - Region C]
    A <-->|Upstream fetch when needed| O[Origin server]
    B <-->|Upstream fetch when needed| O
    C <-->|Upstream fetch when needed| O
```

The diagram is a logical view; routing does not necessarily involve a separate proxy in the content delivery path. An additional regional cache or origin shield may sit between edge servers and the origin.

### Cache Hit vs Cache Miss

```mermaid
sequenceDiagram
    participant C as Client
    participant E as CDN Edge
    participant O as Origin
    C->>E: Request resource
    alt Fresh cache hit
        E-->>C: Return cached resource
    else Cache miss
        E->>O: Fetch resource
        O-->>E: Return resource
        Note over E: Cache if eligible
        E-->>C: Return resource
    end
```

## Important Concepts

| Concept | Explanation |
|---|---|
| TTL (Time to Live) | Controls how long cached content is considered fresh. Expired content may need revalidation or refetching. |
| Cache key | Identifies a cached object; may include the URL, query parameters and selected headers, depending on configuration. |
| Cache invalidation / purge | Removes or invalidates cached content before its normal freshness period ends. |
| Versioned URLs | Use a new URL when content changes, e.g. `app.v2.js`, allowing long caching lifetimes for immutable files. |
| Origin shielding | An additional shared caching layer that can reduce duplicate origin requests from multiple edges. |
| Cache hit ratio | Cache hits divided by total relevant cache requests. A higher ratio generally reduces upstream fetches. |

HTTP caching directives such as `Cache-Control: public, max-age=3600` can allow shared caching for eligible content. `s-maxage` can specify freshness for shared caches, while `private` and `no-store` restrict caching. Actual behavior also depends on CDN configuration. Never cache personalized or sensitive responses in a shared cache without an explicitly safe policy.

## When to Use

- Websites serving images, CSS, JavaScript and fonts.
- Video streaming and large file or software downloads.
- E-commerce websites with geographically distributed audiences.
- Public APIs with cacheable, non-personalized responses.
- Applications experiencing traffic spikes or repeated requests for identical content.

## Pros

- Lower latency for content delivered from suitable edge locations.
- Reduced origin traffic and bandwidth demand.
- Improved ability to handle geographically distributed traffic and spikes.
- Potentially faster downloads and better user experience.
- Some CDN providers offer additional security features such as DDoS mitigation, TLS termination and WAF capabilities.

## Cons

- Cached content may become stale if freshness and invalidation are poorly configured.
- Cold caches and low cache hit ratios can still place substantial load on the origin.
- Additional cost, configuration and operational complexity.
- Incorrect cache keys or policies can expose personalized content.
- CDN outages or routing problems can affect availability.
- A CDN does not automatically solve database, application or last-mile network bottlenecks.

## When to Use What?

| Scenario | Recommended approach |
|---|---|
| Versioned static assets | Long TTL with immutable/versioned URLs. |
| Large game or software downloads | CDN caching for versioned, eligible files; consider origin shielding. |
| Frequently changing public content | Short TTL, revalidation or explicit purge as needed. |
| Personalized dashboard or sensitive data | Bypass shared caching unless an explicitly safe policy is designed. |
| Dynamic, non-cacheable requests | CDN proxy or acceleration features where useful; origin still processes requests. |
| Repeated database queries | Application-level caching (e.g., Redis), potentially alongside a CDN. |

### CDN vs Application Cache

| Aspect | CDN | Application cache |
|---|---|---|
| Location | Distributed edge infrastructure | Within or near application infrastructure |
| Typical content | HTTP responses, static assets, media | Query results, computed values, application data |
| Main objective | Reduce delivery latency and origin traffic | Reduce backend computation and database queries |
| Common examples | Cloudflare CDN, Amazon CloudFront, Fastly | Redis, Memcached |

Both can coexist in the same architecture.

## Key Takeaways

- A CDN brings eligible content closer to users through distributed edge infrastructure.
- Cache hits avoid upstream fetches; misses may fetch from another cache or the origin.
- Cacheability, freshness, cache keys and invalidation are critical design decisions.
- CDNs improve scalability but do not provide unlimited capacity or eliminate every bottleneck.
- A CDN complements application-level caching, rather than replacing it.
