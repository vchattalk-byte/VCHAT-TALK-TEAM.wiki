# RF-5.3 – Refactor ChatWebSocketHandler  
Sprint 5

This document describes the refactoring work completed in Sprint 5 for  
**RF-5.3: Refactor ChatWebSocketHandler – Remove Switch-Case & Integrate CommandExecutor**.

---

## 🎯 Objective

- Remove `switch-case` logic from `ChatWebSocketHandler`
- Integrate `CommandExecutor` through a dedicated processing layer
- Apply **Single Responsibility Principle (SRP)** across WebSocket-related classes
- Reduce handler complexity and improve maintainability and extensibility

---

## ❌ Before Refactor

- `ChatWebSocketHandler` was responsible for:
  - Parsing incoming messages
  - Command detection
  - Broadcasting messages
  - Handling join / leave logic
  - Rate limiting
- Heavy use of `switch-case` for message handling
- Tight coupling between WebSocket layer and business logic
- Large handler file (~250+ lines)
- Violated SRP (multiple responsibilities in one class)

---

## ✅ After Refactor

- `ChatWebSocketHandler` now **only manages WebSocket lifecycle**
- All message processing logic is delegated to dedicated services
- No `switch-case` logic remains in the handler
- Command handling is routed through `CommandExecutor`

---

## 🧩 New Extracted Components

### 1. MessageProcessor

**Responsibility:**
- Deserialize incoming JSON messages
- Classify messages:
  - JOIN
  - Regular MESSAGE
  - COMMAND (content starts with `/`)
- Invoke `CommandParserService` and `CommandExecutor`
- Delegate chat messages to `ChatService`

This component acts as the central message-processing layer, fully decoupled from the WebSocket handler.

---

### 2. BroadcastService

**Responsibility:**
- Send messages to:
  - All connected sessions (broadcast)
  - A specific WebSocket session
- Serialize `MessageDTO` to JSON
- No business logic included

This cleanly separates message delivery from chat logic and handler logic.

---

### 3. RateLimiter

**Responsibility:**
- Prevent message spamming per WebSocket session
- Enforce minimal delay between messages
- Clean up session data on disconnect

The handler only checks the limiter without knowing its internal implementation.

---

## 🔧 Modified Components

### ChatWebSocketHandler

- Responsibilities reduced to:
  - `afterConnectionEstablished`
  - `afterConnectionClosed`
  - `handleTextMessage`
- No message parsing or routing logic
- No `switch-case`
- Delegates message handling entirely to `MessageProcessor`

---

### ChatService

- Contains **core chat business logic only**:
  - User join / leave
  - Message validation
  - Routing (global vs private chat)
- Collaborates with:
  - `UserRegistry`
  - `SessionRegistry`
  - `PrivateChatRegistry`
  - `BroadcastService`

---

## 📈 Benefits

- Full compliance with **Single Responsibility Principle**
- Improved testability:
  - Each service can be unit-tested independently
  - No need for real WebSocket sessions when testing logic
- Easier extensibility:
  - Adding new commands does not affect the handler
  - Message-processing rules can evolve without architectural changes
- Reduced coupling and cleaner architecture
- Lightweight, framework-focused WebSocket handler

---

## 📝 Summary

RF-5.3 significantly improves the chat server architecture by:
- Clearly separating responsibilities
- Eliminating complex conditional logic from the handler
- Establishing a scalable foundation for future features such as:
  - Advanced commands
  - Moderation
  - Auditing and logging
  - Chat scalability improvements
