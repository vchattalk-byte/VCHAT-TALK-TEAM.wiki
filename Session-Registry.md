# CHAT-011 – Manage Active Sessions (Session Registry)(SPRINT 3)

## Ticket Information

* **Ticket ID:** CHAT-011
* **Title:** Manage Active Sessions (Session Registry)
* **User Story:** US-3.3

---

## Objective

The objective of this ticket is to build a mechanism to **manage and track all active WebSocket sessions**, in order to support the following functionalities:

* Broadcasting messages to all connected clients
* Sending messages to **a specific client by sessionId**
* Ensuring the system **does not suffer from memory leaks** when clients disconnect

---

## Solution Overview

The solution is implemented using a **SessionRegistry** based on `ConcurrentHashMap` to store active WebSocket sessions.

* **Key:** `sessionId` (String)
* **Value:** `WebSocketSession`

Using `ConcurrentHashMap` provides:

* Thread-safety when multiple clients connect concurrently
* Good performance in real-time WebSocket environments


---

## Overall Architecture

```
Client
   │
   ▼
WebSocketHandler
   │
   ▼
SessionRegistry (ConcurrentHashMap)
```

* `WebSocketHandler` is responsible for:
  * Adding a session when a client connects
  * Removing a session when a client disconnects
* `SessionRegistry` acts as the **central data source** for all active sessions

---

## Implementation Details

### 1. SessionRegistry

#### Purpose

Manages the lifecycle of WebSocket sessions:

* Store sessions when a connection is established
* Remove sessions when a connection is closed
* Provide helper methods to access sessions

#### Data Structure

* `ConcurrentHashMap<String, WebSocketSession>`

#### Implemented Methods

| Method                           | Description                          |
| -------------------------------- | ------------------------------------ |
| `addSession(sessionId, session)` | Add a new session to the registry    |
| `removeSession(sessionId)`       | Remove a session from the registry   |
| `findSessionById(sessionId)`     | Find a session by sessionId          |
| `getAllSessions()`               | Retrieve all active sessions         |

#### Logging

* Logs the list of active sessions after each:
  * Client connection
  * Client disconnection

Helps to:

* Debug session counts
* Detect memory leaks

---

### 2. Integration with WebSocketHandler

#### When a client connects (`afterConnectionEstablished`)

* Retrieve `sessionId` from `WebSocketSession`
* Call `SessionRegistry.addSession()`
* Log the current number of active sessions

#### When a client disconnects (`afterConnectionClosed`)

* Retrieve `sessionId`
* Call `SessionRegistry.removeSession()`
* The registry is updated **immediately**
* Log the updated session list

---

## Acceptance Criteria – Achieved Results

### ✅ Registry logs the list of active sessions

* After each connect/disconnect, the system logs:
  * `sessionId`
  * Total number of active sessions

### ✅ Registry updates immediately on client disconnect

* Sessions are removed from `ConcurrentHashMap` directly in `afterConnectionClosed`
* No “orphan” sessions remain

### ✅ No memory leaks

* Session count is always accurate
* After all clients disconnect → session count = 0