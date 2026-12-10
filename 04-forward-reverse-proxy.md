# Forward Proxy vs. Reverse Proxy

> 20 Days of System Design — Day 04/20

A proxy is an intermediary that forwards requests between clients and destination servers. The primary distinction is **which side it represents**.

## 1. Forward Proxy

### Definition

A forward proxy acts on behalf of clients, forwarding their requests to destination servers and returning responses. It is commonly used to manage outbound traffic from a client or organization.

### Real-Life Example

An employee accesses a website through a company-controlled proxy. The proxy checks access policies, forwards permitted requests, and returns the website's response.

### Architecture

```mermaid
flowchart LR
    C[Office Clients] --> P[Forward Proxy]
    P --> W[Internet Websites]
    W -. Response .-> P
    P -. Response .-> C
```

### When to Use

- Enforce organizational internet access policies.
- Filter or monitor outbound web traffic.
- Provide controlled internet access for internal systems.
- Reduce direct exposure of client IP addresses to destination servers.
- Cache eligible content when supported by the protocol and proxy configuration.

### Pros

- Centralized outbound access control and logging.
- Supports content filtering and policy enforcement.
- Can mask the originating client's IP address from destination servers.
- Can reduce repeated upstream requests through caching where applicable.

### Cons

- Introduces an additional network hop and potential latency.
- Can become a bottleneck or single point of failure without redundancy.
- May require client configuration or network-level interception.
- HTTPS limits content inspection and caching unless appropriate, authorized TLS interception is configured.
- Does not guarantee anonymity or encryption; the proxy itself may observe traffic metadata.

### Common Tools

- Squid
- mitmproxy (primarily for development and traffic inspection)

---

## 2. Reverse Proxy

### Definition

A reverse proxy acts on behalf of one or more backend servers. It receives incoming client requests, selects an appropriate upstream server, forwards requests, and returns responses. It may also respond directly from a cache or reject requests based on configured rules.

### Real-Life Example

A hotel receptionist receives guest requests and forwards them to the appropriate department, such as housekeeping or room service. Guests interact with reception rather than contacting departments directly.

### Architecture

```mermaid
flowchart LR
    U[Internet Users] --> P[Reverse Proxy]
    P --> A[Backend Server A]
    P --> B[Backend Server B]
    P --> C[Backend Server C]
    A -. Response .-> P
    B -. Response .-> P
    C -. Response .-> P
    P -. Response .-> U
```

### When to Use

- Expose a public endpoint while keeping backend servers private.
- Distribute incoming traffic across application instances.
- Route requests by hostname, URL path, or other request attributes.
- Terminate TLS connections centrally.
- Cache eligible HTTP responses.
- Apply centralized request filtering, rate limits, or authentication where supported and configured.

### Pros

- Abstracts backend topology from clients.
- Supports load balancing and health-aware routing when configured.
- Simplifies centralized TLS certificate management.
- Can improve response times through caching and connection reuse.
- Provides a centralized location for security policies and request logging.

### Cons

- Introduces an additional network hop and operational complexity.
- Can become a bottleneck or single point of failure without redundancy.
- Incorrect cache configuration can serve stale or sensitive content.
- TLS termination requires careful certificate and upstream connection management.
- Backend applications must handle forwarded headers securely and trust only authorized proxies.

### Common Tools

- NGINX
- HAProxy
- Traefik
- Envoy

---

## 3. Forward Proxy vs. Reverse Proxy — Comparison

| Parameter | Forward Proxy | Reverse Proxy |
|---|---|---|
| Represents | Client | Backend server |
| Primary traffic | Outbound client requests | Inbound service requests |
| Typical operator | Client-side organization or proxy provider | Service owner |
| Main purpose | Outbound access control and mediation | Inbound routing and backend abstraction |
| IP abstraction | Can hide originating client IP from destinations | Can hide backend addresses from public clients |
| Load balancing | Not its defining purpose | Common optional capability |
| Caching | Supported in some configurations | Common for eligible HTTP responses |
| TLS | May tunnel HTTPS or perform authorized inspection | May terminate TLS and optionally re-encrypt upstream traffic |
| Common tools | Squid, mitmproxy | NGINX, HAProxy, Traefik, Envoy |

## 4. When to Use What?

| Scenario | Recommended approach |
|---|---|
| Restrict employee access to certain websites | Forward Proxy |
| Monitor organizational outbound web traffic | Forward Proxy |
| Control internet access for internal applications | Forward Proxy |
| Route public requests to multiple application servers | Reverse Proxy |
| Hide private backend endpoints from public users | Reverse Proxy |
| Centralize HTTPS termination for a web application | Reverse Proxy |
| Cache public website responses near the service entry point | Reverse Proxy |
| Control outbound traffic and protect inbound service endpoints | Both |

## 5. Reverse Proxy vs. Load Balancer

A reverse proxy can perform load balancing, but the concepts are not identical.

- A reverse proxy mediates client requests on behalf of backend services. It can operate with a single backend.
- A load balancer distributes traffic across multiple targets. It may operate at the transport layer (Layer 4) or application layer (Layer 7), and not every load balancer acts as an HTTP reverse proxy.
- An HTTP reverse proxy can also provide Layer 7 load balancing, caching, request routing, and TLS termination, depending on configuration.

## 6. Can Both Be Used Together?

Yes. For example, a corporate employee can access an e-commerce website through a company forward proxy, while the e-commerce platform uses a reverse proxy to route requests to its backend servers.

```mermaid
flowchart LR
    C[Employee] --> F[Forward Proxy]
    F --> I[Internet]
    I --> R[Reverse Proxy]
    R --> A[Application Server A]
    R --> B[Application Server B]
```

## 7. Key Takeaways

- **Forward Proxy = Acts on behalf of the client.**
- **Reverse Proxy = Acts on behalf of the server.**
- Both forward requests and return responses; the distinction is not the direction of the arrows.
- A forward proxy primarily manages outbound client traffic.
- A reverse proxy primarily manages inbound service traffic.
- Security, caching, load balancing and TLS capabilities depend on the implementation and configuration.
- Neither proxy automatically guarantees security, anonymity, performance, or high availability.
- Both can coexist within the same system architecture.

---

**20 Days of System Design — Day 04/20**

Complex Concepts. Simple Examples.

Created by Himanshu Arora

YouTube: https://www.youtube.com/@arorahiman87
