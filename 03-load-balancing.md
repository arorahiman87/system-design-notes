# Day 03/20 — Load Balancing & Algorithms

## 1. Load Balancing

### Definition
Load balancing distributes incoming traffic across multiple backend servers to improve resource utilization, scalability, and availability.

### Real-Life Example
Imagine an e-commerce flash sale such as Flipkart's Big Billion Days. Thousands of requests arrive simultaneously to browse products, add items to carts, and check out. A load balancer distributes these requests across available application servers instead of sending everything to one server.

> This is an illustrative architecture, not a description of Flipkart's verified internal implementation.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Application Server A]
    LB --> B[Application Server B]
    LB --> C[Application Server C]
```

### When to Use
- Applications running multiple backend instances.
- Systems experiencing high or unpredictable traffic.
- Services requiring redundancy and horizontal scaling.

### Pros
- Distributes traffic across available resources.
- Supports horizontal scaling and rolling deployments.
- Improves availability when sufficient redundancy is configured.

### Cons
- Adds infrastructure and operational complexity.
- Can introduce additional latency.
- Can become a bottleneck or single point of failure without redundancy.

---

## 2. Round Robin

### Definition
Routes incoming requests or connections to eligible servers in a repeating sequence, depending on the load balancer's implementation.

**Example:** A → B → C → A → B → C

### When to Use
- Servers have similar processing capacities.
- Requests have relatively similar resource requirements and durations.

### Pros
- Simple to implement and understand.
- Low scheduling overhead.
- Distributes assignments evenly over time.

### Cons
- Does not account for current server workload or connection duration.
- Equal request counts do not guarantee equal resource utilization.

---

## 3. Weighted Round Robin

### Definition
Distributes traffic in proportion to configured server weights. Higher-weight servers receive a larger share of assignments over time.

| Server | Weight | Example distribution (8 requests) |
|---|---:|---:|
| A | 1 | 2 |
| B | 2 | 4 |
| C | 1 | 2 |

### When to Use
- Backend servers have different processing capacities.
- Traffic shares can be configured based on measured capacity.

### Pros
- Accounts for differences in server capacity.
- Provides predictable traffic proportions.

### Cons
- Weights require configuration and tuning.
- Static weights do not automatically reflect current load.
- Twice the CPU does not necessarily mean twice the throughput.

---

## 4. Least Connections

### Definition
Routes a new connection to the eligible server with the fewest active connections.

| Server | Active connections |
|---|---:|
| A | 20 |
| B | 5 |
| C | 2 |

The next connection goes to Server C.

### When to Use
- Connection durations vary significantly.
- Concurrent connections are a reasonable proxy for server workload.

### Pros
- Adapts to changing connection counts.
- Helps distribute long-lived connections more evenly.

### Cons
- Requires tracking active connections.
- Connection count does not necessarily represent CPU usage or request cost.
- May be unsuitable for unequal server capacities unless weighting is supported.
- Multiplexed protocols can carry many requests over a single connection.

---

## 5. IP Hash

### Definition
Uses a hash of the client's IP address to select a backend server. A client with the same IP generally reaches the same server while the routing configuration and backend pool remain stable.

```mermaid
flowchart LR
    IP[Client IP] --> H[Hash Function]
    H --> S[Selected Server]
```

### When to Use
- Basic client affinity is desirable.
- Cookie-based affinity is unavailable or unnecessary.

### Pros
- Deterministic server selection under stable conditions.
- Can provide affinity without application cookies.

### Cons
- Multiple users behind a shared NAT or proxy IP may overload one server.
- A changing client IP may change the selected server.
- Backend pool changes may remap clients.
- IP addresses are not reliable user or session identifiers.

> Consistent Hashing, which can reduce key remapping when the server pool changes, will be covered separately on Day 13.

---

## 6. Session Stickiness (Session Affinity)

### Definition
A routing policy that attempts to send subsequent requests belonging to the same session to the same backend server. It can be implemented using affinity cookies or hash-based routing, depending on the load balancer.

### Example
Suppose a shopping application stores cart session data locally on Server A. If the next request reaches Server B, that server may not have access to the cart session. Session affinity can route subsequent requests back to Server A.

```mermaid
flowchart TD
    U[User Session] --> LB[Load Balancer - Session Affinity]
    LB --> A[Server A - Local Session State]
    LB -. Other sessions .-> B[Server B]
```

### When to Use
- Legacy or stateful applications with server-local session data.
- Applications that benefit from maintaining backend affinity.

### Pros
- Helps preserve access to server-local session state.
- Can reduce changes needed to support legacy applications.

### Cons
- Can create uneven traffic distribution.
- Session data may be lost if the assigned server fails.
- Makes scaling and deployments more complicated.
- Requires an appropriate affinity mechanism and expiration policy.

### Alternative: Shared Session Storage
Store session data in a shared session store, such as Redis, so any application server can access it. This reduces dependence on sticky sessions, but the shared store must also be designed for availability and capacity.

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[Server A]
    LB --> B[Server B]
    A --> R[(Shared Session Store)]
    B --> R
```

---

## 7. Health Checks

### Definition
Mechanisms used to determine whether backend servers are healthy enough to receive traffic. Active health checks periodically probe servers; passive checks infer failures from observed traffic.

### Example
An HTTP health check might return:

- Server A: HTTP 200 OK — healthy.
- Server B: Timeout — marked unhealthy after the configured failure threshold.
- Server C: HTTP 200 OK — healthy.

The load balancer stops assigning new traffic to Server B and routes it to healthy servers. Recovery checks can return Server B to the pool when appropriate.

### When to Use
- Redundant application deployments.
- Systems requiring automatic detection of unhealthy backend instances.

### Pros
- Helps avoid routing new traffic to unhealthy servers.
- Supports automated failover and recovery.
- Improves availability when remaining servers have sufficient capacity.

### Cons
- Failure detection is not instantaneous.
- Poorly designed checks can mark healthy servers unhealthy or miss real failures.
- In-flight requests may still fail.
- Health checks do not recover lost server-local session data.

---

## 8. When to Use What?

| Algorithm / mechanism | Recommended use | Main limitation |
|---|---|---|
| Round Robin | Similar servers and workloads | Ignores current load |
| Weighted Round Robin | Different server capacities | Requires weight tuning |
| Least Connections | Variable connection durations | Connection count is an imperfect load metric |
| IP Hash | Basic IP-based affinity | Shared IPs and remapping |
| Session Stickiness | Server-local session state | Uneven load and session loss on failure |
| Health Checks | Detecting unhealthy backends | Detection delay and imperfect checks |

Session stickiness and health checks are supporting routing mechanisms, not standalone traffic-distribution algorithms in the same sense as Round Robin or Least Connections.

---

## 9. Layer 4 vs. Layer 7 Load Balancing

| Feature | Layer 4 (Transport) | Layer 7 (Application) |
|---|---|---|
| Routing inputs | IP addresses, ports, transport information | HTTP paths, hosts, headers, cookies |
| Typical use | TCP/UDP traffic | HTTP/HTTPS applications and APIs |
| Routing flexibility | Transport-level decisions | Content-aware decisions |
| Trade-off | Less application-level inspection | More processing and configuration complexity |

Layer 7 routing requires access to the relevant application-layer information, such as terminating TLS for encrypted HTTP traffic.

---

## Key Takeaways

- Load balancing distributes traffic; scaling increases system capacity.
- Equal traffic distribution does not necessarily mean equal workload distribution.
- Choose algorithms based on server capacity, connection duration, workload characteristics, and affinity requirements.
- Sticky sessions maintain affinity but do not guarantee session recovery after failure.
- Shared session storage can reduce reliance on stickiness.
- Health checks help route new traffic away from unhealthy servers but do not guarantee zero downtime.
- Load balancers themselves need adequate capacity and redundancy.
- There is no universally best load-balancing algorithm.

---

**20 Days of System Design — Day 03/20**  
Complex Concepts. Simple Examples.

Created by Himanshu Arora  
YouTube: https://www.youtube.com/@arorahiman87
