# API Gateway

**20 Days of System Design — Day 05/20**

## 1. Definition

An API Gateway is a component that acts as a logical entry point for client API requests. It routes requests to appropriate backend services and can enforce centralized API policies such as authentication, rate limiting, logging, and request transformation.

A logical entry point does not have to be a single physical instance. Multiple gateway instances can provide redundancy and scalability.

## 2. Real-Life Example

Imagine a shopping mall with a central information desk. Instead of searching for every department yourself, you approach the desk, which directs you to the appropriate department, checks access permissions when required, and manages incoming visitors.

Similarly, an API Gateway directs client requests to the appropriate backend services and applies configured policies.

## 3. Architecture

```mermaid
flowchart TD
    A[Mobile App] --> G[API Gateway]
    B[Web App] --> G
    G -->|GET /products| P[Product Service]
    G -->|POST /orders| O[Order Service]
    G -->|POST /payments| S[Payment Service]
```

### Request Flow

1. A client sends an API request to the gateway.
2. The gateway matches the request to a configured route and applies applicable policies.
3. Valid requests are forwarded to the appropriate backend service.
4. The backend processes the request and returns a response through the gateway.
5. Requests that violate policies may be rejected without reaching the backend.

## 4. Core Responsibilities

| Responsibility | Description |
|---|---|
| Request Routing | Routes requests based on path, method, host, or other configured rules. |
| Authentication | Validates credentials or tokens to establish client identity. |
| Authorization | Enforces applicable access policies; services may still need resource-level authorization. |
| Rate Limiting | Restricts request volume according to configured limits. |
| Logging and Monitoring | Records request metadata, latency, errors, and status codes without exposing secrets. |
| Request Transformation | Modifies headers, parameters, or payloads when configured. |
| TLS Termination | Terminates client TLS connections; upstream connections may also use TLS. |
| Load Balancing | Distributes traffic among backend instances when supported and configured. |
| Caching | Serves eligible cached responses where supported and configured. |
| API Versioning | Routes requests to different API versions. |

Not every gateway supports or enables all these capabilities.

### Example HTTP Responses

| Status | Meaning |
|---|---|
| 401 Unauthorized | Missing or invalid authentication credentials. |
| 403 Forbidden | Access is not permitted. |
| 429 Too Many Requests | Configured rate limit exceeded. |
| 502 Bad Gateway | Invalid response from an upstream service. |
| 504 Gateway Timeout | Upstream service did not respond in time. |

## 5. When to Use

- Applications exposing multiple backend services through a consistent public API.
- Microservices architectures requiring centralized API policies.
- Systems serving web, mobile, and third-party API clients.
- Public APIs requiring authentication, quotas, monitoring, and version management.
- Systems where clients should not need to know individual backend service addresses.

## 6. Pros

- Simplifies client-to-backend communication.
- Centralizes common API policies and observability.
- Abstracts backend service locations and changes from clients.
- Reduces duplicated infrastructure-level policy implementation.
- Supports independent evolution of backend services and public API routes.
- Can help reduce direct public exposure of backend services.

## 7. Cons

- Adds a network hop and potential processing latency.
- Can become a bottleneck or single point of failure without sufficient capacity and redundancy.
- Increases infrastructure and operational complexity.
- Misconfigured routing or policies can affect multiple services.
- Centralizing business logic in the gateway creates tight coupling.
- Advanced policy processing may increase infrastructure costs.

## 8. API Gateway vs. Reverse Proxy vs. Load Balancer

| Parameter | API Gateway | Reverse Proxy | Load Balancer |
|---|---|---|---|
| Primary purpose | API routing and management policies | Represent and proxy traffic to backend servers | Distribute workloads across available targets |
| Routing | API-aware routes and policies | Host, path, or other configured rules | Algorithm-based and/or application-aware routing |
| Authentication | Common capability | Possible with configuration or extensions | Depends on implementation |
| Rate limiting | Common capability | Possible with configuration | Depends on implementation |
| Load distribution | Often supported | Often supported | Core responsibility |
| Typical use | Managing public or internal APIs | Fronting web applications and services | Scaling redundant service instances |

These categories overlap. An API Gateway often acts as a reverse proxy and may also perform load balancing. A reverse proxy can support API policies too. The distinction is primarily the intended role, not a rigid feature boundary.

## 9. When to Use What?

| Scenario | Recommended Approach |
|---|---|
| Route website traffic to backend servers | Reverse proxy |
| Distribute traffic across identical application instances | Load balancer |
| Expose multiple services with centralized API policies | API Gateway |
| Simple application with one backend and minimal policy needs | Direct endpoint or reverse proxy may suffice |
| Public API requiring quotas, authentication, and versioning | API Gateway |
| Large distributed system with several layers of traffic management | Combine components as required |

## 10. Common Tools

- Amazon API Gateway
- Azure API Management
- Google Cloud API Gateway
- Kong Gateway
- Spring Cloud Gateway
- Apache APISIX

Choose based on deployment model, protocol support, policy requirements, performance, and operational cost.

## 11. Design Considerations

- Deploy redundant gateway instances and monitor latency, throughput, and error rates.
- Configure upstream timeouts and bounded retries; do not blindly retry non-idempotent operations such as payments.
- Keep domain-specific business logic and resource-level authorization in the appropriate services.
- Protect backend services from unauthorized direct access using network and service-level controls.
- Avoid caching personalized or sensitive responses unless cache isolation and policies are correct.
- API gateways primarily manage client-to-service traffic; internal service-to-service traffic may require separate mechanisms.

## 12. Key Takeaways

- An API Gateway is a logical entry point for API clients.
- It combines request routing with configurable API management policies.
- API Gateways, reverse proxies, and load balancers have overlapping capabilities but different primary roles.
- An API Gateway does not require a microservices architecture and is not mandatory for every application.
- High availability requires redundancy, capacity planning, and correct configuration.
- Keep the gateway focused on cross-cutting concerns rather than business logic.

---

**Complex Concepts. Simple Examples.**

Created by Himanshu Arora | [YouTube](https://www.youtube.com/@arorahiman87)
