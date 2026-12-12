# Chapter 21: WebSocket and STOMP Messaging

Most HTTP interactions are request-response: a client asks, the server responds, and the exchange is complete. WebSocket creates a persistent connection that supports messages in both directions. STOMP is a messaging protocol often layered over WebSocket to add destinations and message semantics. Use it when the product needs live updates, not merely because the technology is available.

## 1. When WebSocket fits

WebSocket can fit chat, live dashboards, collaborative editing, or server-pushed status updates. It may be unnecessary for data that changes rarely; periodic HTTP polling can be simpler. WebSocket introduces connection lifecycle, authorization, scaling, reconnect, delivery, and message-size concerns.

The browser begins with an HTTP handshake and then upgrades to a WebSocket connection. A network proxy, load balancer, and server must all support the upgrade. A connection can disconnect at any time, so the application should not treat it as permanent state.

## 2. STOMP concepts

STOMP provides destination names and commands such as sending and subscribing. A client might:

- send a message to an application destination such as `/app/chat`;
- subscribe to a broadcast destination such as `/topic/announcements`;
- subscribe to a user-specific destination when the application supports it.

The application destination prefix routes client messages to application handlers. The broker destination prefix routes messages to subscribers. A “topic” is not automatically private: every authorized subscriber to that destination may receive the message.

## 3. Configure a simple broker

Spring's message-broker configuration can wire a STOMP endpoint and an in-memory simple broker:

```java
@Configuration
@EnableWebSocketMessageBroker
class WebSocketConfiguration implements WebSocketMessageBrokerConfigurer {
    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
                .setAllowedOrigins("https://app.example.com");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");
        registry.enableSimpleBroker("/topic", "/queue");
    }
}
```

The endpoint `/ws` is where the client establishes the connection. Messages sent to `/app/...` are routed to annotated handlers. Destinations under `/topic` or `/queue` are handled by the configured broker. The in-memory simple broker is useful for learning and small cases, but it is not a durable, clustered broker.

Allow only the browser origins the application intends to trust. Origin checks help constrain browser connections; they do not authenticate users and do not replace authorization.

## 4. Receive and broadcast messages

```java
public record ChatMessage(String text) {}
public record ChatNotice(String text) {}

@Controller
class ChatController {
    @MessageMapping("/chat")
    @SendTo("/topic/chat")
    ChatNotice receive(ChatMessage message) {
        return new ChatNotice(message.text());
    }
}
```

A client sends a `ChatMessage` to `/app/chat`. Spring converts it to the method argument, invokes the handler, and sends the returned `ChatNotice` to subscribers of `/topic/chat`. In a real application, validate the message, limit its size, identify the sender from authenticated server-side context, and avoid trusting a sender name in the payload.

Records are concise data carriers in supported Java versions. Use regular immutable classes when the project's Java baseline requires it.

## 5. Broker choices and delivery guarantees

The simple broker keeps subscription state in the application process. Multiple server instances do not automatically share subscriptions or coordinate broadcasts. An external broker relay can connect Spring to a message broker that supports the required protocol, which may help with scaling and broker features.

Neither using WebSocket nor STOMP automatically guarantees durable delivery to disconnected clients. Define whether messages are transient, replayable, or stored. If a client must not miss a business event, persist it and provide a recovery mechanism, or use a durable messaging design.

## 6. Security and authorization

WebSocket connections need authentication and message-level authorization. A user who can connect is not automatically allowed to subscribe to every destination or send every command. Use the application's security integration to authorize inbound messages and subscriptions. Do not rely on a secret or user ID supplied in a message body as proof of identity.

Cross-origin policy is only one part of connection security. Validate origins, authenticate the connection, authorize destinations, validate each payload, and protect against abuse with rate and size limits. Consider browser cookie behavior and CSRF protections for connection establishment where applicable.

Never broadcast personal or tenant-specific data to a public topic. Use user-specific destinations or application-level subscription authorization when a message should reach only a particular user or group.

## 7. Connection lifecycle and client behavior

Clients must handle connect, subscribe, disconnect, and reconnect. After reconnect, they may need to re-establish subscriptions and fetch a current snapshot over HTTP. If the application publishes while a client is disconnected, the client may miss the update unless there is a replay/store mechanism.

Do not maintain critical business state only in a WebSocket session. Store durable state in a database or broker. WebSocket is a transport connection, not a database.

## 8. Backpressure and resource limits

Long-lived connections consume resources. Set sensible limits for concurrent connections, message size, subscription count, idle time, and send rate. A slow client can accumulate queued output; decide whether to drop, disconnect, or buffer within a bounded limit. Monitor active connections and outbound queue pressure.

Avoid performing slow database queries or external HTTP calls directly on a messaging thread without clear capacity controls. Move heavy work to an appropriate service/worker and return a status or event when it completes.

## 9. Testing message flows

Test the handler logic directly for validation and business behavior. A WebSocket/STOMP integration test can verify endpoint registration, message conversion, destination routing, and authorization. Test denied subscriptions as well as successful ones. Include malformed messages and oversized payload rejection where relevant.

For a multi-instance deployment, a single-process test cannot verify broker relay behavior or cross-node delivery. Use integration tests against the chosen broker or deployment environment for those guarantees.

## Exercises with answers

### Exercise 1: HTTP or WebSocket?

A dashboard needs live updates every few seconds, but reconnecting and missed messages are not a problem. Name two reasonable options.

**Answer:** HTTP polling may be simpler; WebSocket can be appropriate if low-latency server push is valuable. Compare implementation and infrastructure costs rather than assuming WebSocket is always best.

### Exercise 2: destination prefixes

In the configuration above, which prefix routes client messages to `@MessageMapping` handlers?

**Answer:** `/app` is the application destination prefix. `/topic` and `/queue` are broker destination prefixes for subscribers.

### Exercise 3: simple broker durability

Does an in-memory simple broker guarantee that a disconnected user receives every message later?

**Answer:** No. It is not a durable replay store. Persist important events and provide a recovery/history mechanism if clients must not miss them.

### Exercise 4: origin versus identity

If the browser origin is allowed, does that prove the user may subscribe to `/topic/admin`?

**Answer:** No. Origin controls browser cross-origin access, while authentication identifies a user and authorization decides which destination they may access.

### Exercise 5: user identity

Should a chat handler trust a `senderId` field in the submitted message body?

**Answer:** No. Derive sender identity from the authenticated server-side principal. The payload can be forged by the client.

## Challenge: design a live book-status update

Design a WebSocket message that notifies subscribers when a book's availability changes. Include the server-side event flow, authorization, reconnect behavior, and how a client can recover missed state.

### Worked solution sketch

An authorized client subscribes to a scoped destination such as `/user/queue/book-updates` or a topic restricted to its tenant. A service commits the availability change, then publishes a small DTO containing book ID, new status, and event time. The server determines the tenant/user from authenticated context rather than trusting a payload field. On reconnect, the client re-subscribes and fetches the latest book state through HTTP; if every transition matters, store events and support a cursor-based replay. Tests verify an authorized subscription receives the event and an unauthorized one is rejected.

## Key takeaways

- WebSocket supports long-lived two-way messaging; use it for a real live-update need.
- STOMP provides message destinations but a topic is not automatically private or durable.
- A simple broker is in-process and may not coordinate across application replicas.
- Authenticate and authorize connections, sends, and subscriptions separately from CORS/origin checks.
- Treat connection loss as normal and design reconnect and state recovery.
- Limit message size, connection counts, and queued output; monitor resource pressure.

## Further reading

- [Spring WebSocket support](https://docs.spring.io/spring-framework/reference/web/websocket.html)
- [STOMP over WebSocket](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
- [Message broker configuration](https://docs.spring.io/spring-framework/reference/web/websocket/stomp/enable.html)
