# Day 16 — WebSockets

## 1. Definition

WebSocket is a communication protocol that establishes a persistent, bidirectional connection between a client and a server. Once connected, both endpoints can independently send messages without initiating a new HTTP request for each message.

- **Persistent connection:** The connection stays open until closed or interrupted.
- **Full-duplex communication:** Both endpoints can send and receive data independently, including simultaneously.
- **Server push:** The server can send a message to a connected client without waiting for another request.
- **Message framing:** The protocol supports text and binary messages, as well as control frames.

## 2. Real-Life Example

Imagine two people communicating over the phone. With periodic polling, one person repeatedly calls the other to ask whether there is anything new. With WebSocket, the call remains connected and either person can speak whenever necessary.

A real-time chat application can use this approach to deliver messages to connected recipients, send typing indicators and update presence information. The persistent connection avoids repeated polling requests while the users are active.

## 3. The Problem with HTTP Polling

In short polling, the client sends HTTP requests at regular intervals to check for updates. The server responds whether or not new data exists.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: Any new messages?
    S-->>C: No updates
    C->>S: Any new messages?
    S-->>C: No updates
    Note over S: New message arrives
    C->>S: Any new messages?
    S-->>C: Return new message
```

Polling is straightforward but can generate unnecessary requests and introduce latency between an update occurring and the next poll.

HTTP connections can themselves be reused. The distinction is that periodic polling requires repeated application-level requests, whereas WebSocket permits independent messages over an established channel.

## 4. How WebSockets Work

### Establishing a connection

1. The client connects to the server using a WebSocket endpoint.
2. In the conventional HTTP/1.1 handshake, the client sends an HTTP Upgrade request containing the required WebSocket negotiation headers.
3. If the server accepts the handshake, it responds with **101 Switching Protocols**.
4. The existing connection switches to WebSocket framing.
5. Both endpoints can now exchange messages independently.
6. Either endpoint can initiate closure. Network interruptions may also terminate the connection.

The 101 response describes the HTTP/1.1 handshake. WebSocket can also be established over HTTP/2 or HTTP/3 using extended CONNECT where supported.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as WebSocket Server
    C->>S: HTTP Upgrade request
    S-->>C: 101 Switching Protocols
    Note over C,S: Persistent WebSocket connection established
    C->>S: Client message
    S->>C: Independent server update
    C->>S: Another client message
    S->>C: Another server update
    C->>S: Close frame
    S-->>C: Close frame
```

### Connection URLs

| Scheme | Meaning |
| --- | --- |
| ws | WebSocket without TLS |
| wss | WebSocket protected by TLS |

Use secure WebSocket connections in production, together with appropriate authentication and authorization.

## 5. System Design Architecture: Real-Time Chat

```mermaid
flowchart TD
    A[User A] <-->|Persistent WebSocket| S[WebSocket Server]
    B[User B] <-->|Persistent WebSocket| S
    S --> M[Message Service]
    M --> DB[(Message Database)]
    M --> S
```

1. Both users establish independent connections to the server.
2. User A sends a chat message over an established connection.
3. The server authenticates and authorizes the operation, and the message service stores it if durable history is required.
4. The system identifies the connected recipient and pushes the message to User B.
5. Application-level acknowledgement can track receipt or delivery when required.

If User B is offline, a WebSocket connection alone cannot deliver the message. The application needs durable storage, offline delivery or synchronization when the user reconnects.

## 6. Scaling WebSockets

Persistent connections consume server resources, including file descriptors, memory, network capacity and connection-management state. A large system typically distributes connections across multiple WebSocket servers.

```mermaid
flowchart TD
    U1[User A] <-->|WebSocket| LB[Load Balancer]
    U2[User B] <-->|WebSocket| LB
    LB <--> W1[WebSocket Server 1]
    LB <--> W2[WebSocket Server 2]
    W1 <--> PS[Shared Pub/Sub or Messaging Layer]
    W2 <--> PS
    W1 <--> R[(Connection Registry)]
    W2 <--> R
    PS <--> MS[Message Service]
    MS --> DB[(Durable Message Store)]
```

### Connection routing

- The load balancer selects a backend during connection establishment.
- An established connection remains associated with its selected backend until closure or failure.
- Reconnecting clients may be routed to a different server.
- Sticky sessions are useful when application state requires reconnecting to the same backend, but are not inherently required by WebSocket.
- A connection registry can map user identifiers to the server or servers holding their active connections.

### Cross-server communication

If User A is connected to Server 1 and User B is connected to Server 2, Server 1 cannot simply write to User B's connection. A shared messaging layer can route the event to Server 2, which delivers it through the established connection.

### Capacity and operational concerns

- Scale using active connection count, message throughput, bandwidth, CPU and memory rather than HTTP request rate alone.
- Configure proxies and load balancers to support WebSocket connections and appropriate idle timeouts.
- Use connection draining during server deployments and controlled client reconnection.
- Bound outbound buffers and manage slow consumers using backpressure, coalescing or disconnect policies appropriate to the application.
- Monitor active connections, handshake failures, reconnect rates, dropped messages, queue depth and message latency.

## 7. Reliability and Connection Management

| Concept | Purpose |
| --- | --- |
| Ping/Pong or heartbeat | Detect inactive or broken connections and help maintain required liveness. |
| Reconnection | Establish a new connection after a failure; use bounded backoff and jitter to reduce reconnect storms. |
| Application acknowledgement | Confirms receipt or processing according to the application's delivery semantics. |
| Message IDs | Support deduplication and tracking. |
| Sequence numbers or cursors | Help detect missing updates and resume from a known position. |
| Durable storage | Preserves messages or events for replay and offline delivery when required. |
| Backpressure | Prevents slow consumers or high message rates from exhausting resources. |

WebSocket itself does not guarantee that business events are delivered after disconnection, that the client processed a message, or that messages are delivered exactly once. These guarantees must be designed at the application layer.

Within an established WebSocket connection, the underlying reliable transport preserves message ordering. Ordering across connections, servers, reconnects and concurrent producers requires additional application-level design.

## 8. Security Considerations

- Use TLS-protected wss connections for production communication.
- Authenticate clients and authorize each subscription and sensitive action.
- Validate browser Origin where applicable to prevent unauthorized cross-site WebSocket use.
- Validate incoming message format and size.
- Apply connection limits, message-rate controls and resource protections.
- Handle token expiry and authorization changes during long-lived sessions.
- Avoid exposing sensitive data through logs, unnecessary query parameters or unauthorized broadcasts.

## 9. When to Use

- Real-time chat and instant messaging.
- Multiplayer games requiring frequent bidirectional updates.
- Collaborative document editing.
- Live dashboards when clients also send interactive commands or subscriptions.
- Real-time notifications with bidirectional interactions.
- Interactive applications requiring low-latency communication in both directions.

## 10. Pros and Cons

| Pros | Cons |
| --- | --- |
| Full-duplex communication | Long-lived connections consume server resources. |
| Low-latency server push | Connection lifecycle management adds complexity. |
| Avoids repeated polling requests | Horizontal scaling requires connection-aware routing. |
| Reduced per-message overhead after handshake | Reconnection and missed-message recovery require application logic. |
| Supports text and binary messages | Slow consumers and high fan-out can create backpressure. |
| Suitable for interactive applications | Proxies, load balancers and infrastructure must support long-lived connections. |

## 11. When to Use What

| Approach | Communication model | Connection behavior | Best use case |
| --- | --- | --- | --- |
| Short Polling | Client requests, server responds | Periodic independent requests; transport connections may be reused | Infrequent updates where simplicity matters |
| Long Polling | Client requests, server waits for an update or timeout | Client opens another request after the response | Compatibility fallback when push protocols are unavailable |
| Server-Sent Events (SSE) | Server-to-client event stream | Long-lived HTTP response | Notifications, live feeds and dashboards primarily receiving updates |
| WebSocket | Full-duplex messaging | Persistent bidirectional channel | Chat, games and highly interactive collaboration |
| Conventional HTTP APIs | Request-response | Independent logical requests; transport may be persistent | CRUD, downloads and operations without continuous real-time messaging |

SSE can be combined with ordinary HTTP requests for client-to-server operations. WebSocket is generally a better fit when both directions need frequent, independently initiated messages over the same logical connection. Neither is automatically the best option for every real-time feature.

## 12. Key Takeaways

- WebSocket enables persistent, full-duplex client-server communication.
- Traditional periodic polling requires clients to repeatedly request updates; WebSocket allows unsolicited server messages after connection establishment.
- The conventional HTTP/1.1 handshake upgrades the connection using a 101 response.
- Each active connection remains associated with its selected backend until closure or failure.
- Distributed WebSocket servers may use a shared messaging layer to reach clients connected to different backends.
- Heartbeats, reconnect handling, backpressure, durable storage, acknowledgements and synchronization are application design concerns.
- Choose WebSocket when bidirectional real-time communication is needed; choose simpler HTTP or SSE patterns when they meet the requirements.
