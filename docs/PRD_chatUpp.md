# Product Requirements Document: Real-Time Collaborative Chat Ecosystem
> Formal specification for the Spring Boot + React Real-Time Chat Application.

---

## 1. Product Overview

The application is a high-concurrency, real-time communication platform designed to facilitate instant messaging through dedicated "Chat Rooms." It bridges the gap between traditional RESTful state management and low-latency duplex communication.

- **Target Users:** Small to medium teams requiring private internal communication or community-driven topical discussion groups.
- **Core Value Proposition:** Seamless, low-latency message delivery with persistent chat history, ensuring users never lose context regardless of when they join a session.
- **Main Features:** Dynamic room creation, real-time message broadcasting via WebSockets, and a responsive, modern UI.

---

## 2. Functional Requirements

### 2.1 User Management & Auth

- **Unique Identity:** Users must provide a unique identifier (Username/Email) to enter the ecosystem.
- **Authentication:** JWT-based stateless authentication (inferred for production readiness) to secure both REST endpoints and WebSocket handshakes.

### 2.2 Room Management

- **Room Creation:** Users can create new chat rooms with a unique ID and descriptive name.
- **Room Discovery:** Users can join existing rooms by entering a specific Room ID.
- **Persistence:** The system must retrieve and display the last $N$ messages (history) upon a user entering a room.

### 2.3 Real-Time Messaging

- **Bidirectional Communication:** Use of STOMP over WebSockets for full-duplex communication.
- **Broadcasting:** Messages sent by an individual are broadcast to all subscribers of the specific `/topic/room/{roomId}`.
- **Message Metadata:** Every message must include a sender ID, timestamp, and room context.

### 2.4 User Presence

- **Join/Leave Notifications:** The system should track and broadcast when a user joins or exits a specific room.

---

## 3. Technical Architecture

The system utilizes a decoupled Client-Server architecture optimized for event-driven updates.

### 3.1 Backend (Spring Boot)

- **Spring Web:** Handles RESTful requests for room metadata and message history.
- **Spring WebSocket + STOMP:** Manages the message broker. Uses an in-memory broker for the tutorial; a production version would interface with RabbitMQ or Redis.
- **JPA/Hibernate:** Manages the persistence layer.

### 3.2 Frontend (React)

- **SockJS & StompJs:** Client-side libraries to maintain a persistent connection to the server.
- **State Management:** React `useState` and `useEffect` hooks manage the message buffer and socket connection lifecycle.
- **Tailwind CSS:** Used for responsive styling and "bubble-chat" UI components.

---

## 4. Database Design

The schema is designed to optimize for read-heavy operations (fetching history) while maintaining write integrity for real-time streams.

| Entity | Field | Type | Constraints |
|---|---|---|---|
| `Room` | `id` | String/UUID | Primary Key, Unique |
| | `name` | String | Not Null |
| `Message` | `id` | Long | Primary Key, Auto-increment |
| | `sender` | String | Not Null |
| | `content` | Text | Not Null |
| | `timestamp` | LocalDateTime | Not Null, Indexed |
| | `room_id` | String | Foreign Key (`Room.id`) |

**Relationship:** A `Room` has a **One-to-Many** relationship with `Message`.

---

## 5. API Specification

### 5.1 REST Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/rooms` | Creates a new chat room |
| `GET` | `/api/v1/rooms/{roomId}` | Retrieves room details |
| `GET` | `/api/v1/rooms/{roomId}/messages` | Retrieves historical messages (paginated) |

### 5.2 WebSocket Flows

- **Connection URL:** `ws://localhost:8080/chat-app`
- **Subscription Path:** `/topic/room/{roomId}` — client listens here
- **Destination Path:** `/app/chat/{roomId}` — client sends messages here

---

## 6. Non-Functional Requirements

- **Scalability:** The backend must be horizontally scalable. Requires a distributed message broker (Redis Pub/Sub) to sync WebSockets across multiple nodes.
- **Performance:** Message delivery latency should be $< 100\text{ms}$ under normal load.
- **Security:** Prevention of Cross-Site Scripting (XSS) in the chat window via sanitization of message content.

---

## 7. Technical Debt & Limitations

| # | Issue | Impact |
|---|---|---|
| 1 | **In-Memory Broker** | Prevents horizontal scaling — users on Server A cannot see messages from Server B. |
| 2 | **Lack of Persistence Tuning** | High-frequency writes to an untuned DB could create bottlenecks on disconnect. |
| 3 | **No JWT WebSocket Validation** | The WebSocket handshake is left open to unauthenticated users. |
| 4 | **State Bloat** | React frontend appends all messages to a local array without a virtual list or cleanup, degrading performance in long sessions. |

---

## 8. Recommendations

### 8.1 Production Hardening

- **External Broker:** Replace the simple broker with RabbitMQ or Redis to support multi-node scaling.
- **Binary Support:** Implement support for image/file attachments by integrating with AWS S3.
- **Message Status:** Add "Delivered" and "Read" receipts using a secondary WebSocket event.

### 8.2 Security & DevOps

- **Rate Limiting:** Implement Bucket4j or Spring Cloud Gateway limits to prevent spam bots from flooding the broker.
- **Containerization:** Utilize Docker and Kubernetes to manage Spring Boot instances and the database.

### 8.3 Feature Roadmap

- **Direct Messaging:** Private 1-on-1 rooms utilizing the same STOMP logic with unique destination prefixes.
- **Rich Text:** Integration of Markdown support for developer-centric chat.
