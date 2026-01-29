This document describes the design and implementation of **US-6.3 – Implement Join & Leave Commands with Context + Registry Model**, which refactors `/join` and `/leave` commands to operate based on **UserSession context** and centralized **Registry components**.

---

## User Story

**As a backend system,**  
**I want** `/join` and `/leave` commands to behave correctly based on the user’s current chat context,  
**so that** users can switch between global chat, rooms, and private chat without inconsistent state or leaked memberships.

---

## Business Requirements

- `/join` must automatically handle context switching
- A session must never remain in:
  - a room **and** private chat at the same time
- `/leave` behavior must depend on the current context:
  - ROOM → leave room
  - PRIVATE → leave private chat
- Context transitions must be explicit and deterministic
- Command logic must not directly manage low-level state

---

## Scope

### In Scope

- `/join #room` command implementation
- `/leave` command refactor
- Context-based behavior routing
- Integration with:
  - `RoomRegistry`
  - `PrivateChatRegistry`
  - `UserSession` context model

### Out of Scope

- Command parsing and validation framework
- Message broadcasting logic
- WebSocket lifecycle management
- Registry internal implementations
- User authentication or authorization

---

## Technical Design

### Core Components

- `JoinCommand`
- `LeaveCommand`
- `UserSession`
- `RoomRegistry`
- `PrivateChatRegistry`

These commands act as **orchestrators**, delegating all state mutation to Registry components.

---

## Context Model

Each `UserSession` maintains a single active context:

```java
enum ChatContext {
    GLOBAL,
    ROOM,
    PRIVATE
}
```
## Design Rationale

- Command layer contains **no stateful logic**
- All membership rules are enforced by registries
- Context acts as a **routing signal**, not a data store
- Eliminates duplicated cleanup logic
- Ensures predictable behavior when switching chat modes

---

## Command Behavior

### JoinCommand (`/join #room`)

#### Behavior

- Validates room ID format (must start with `#`)
- Inspects current `UserSession` context
- Performs automatic cleanup based on context:
  - `PRIVATE` → remove private chat target
  - `ROOM` → leave current room
- Joins the new room
- Updates session context to `ROOM`

#### Result

- Session is guaranteed to belong to **exactly one room**
- No residual private or room state remains

---

### LeaveCommand (`/leave`)

#### Behavior

- Switches on current `UserSession` context

| Context  | Action |
|---------|--------|
| ROOM    | Leave current room, update context to `GLOBAL` |
| PRIVATE | Remove private chat target, update context to `GLOBAL` |
| GLOBAL  | No-op or system feedback |

#### Result

- Session always returns to a clean `GLOBAL` state
- No dangling memberships remain

---

## Invariants

- A session can be in **only one context** at a time
- A session cannot be in both `ROOM` and `PRIVATE`
- `/join` always performs necessary cleanup
- `/leave` always resets context to `GLOBAL`
- No partially-updated context or registry state is observable

---

## Concurrency Model

- Command methods are stateless
- All mutable state is handled by:
  - `RoomRegistry`
  - `PrivateChatRegistry`
- Registries are responsible for thread safety
- Command execution remains deterministic under concurrent access

---

## Acceptance Criteria

- `/join` automatically handles context switching
- `/leave` works correctly for:
  - Room context
  - Private chat context
- Context transitions are explicit and correct
- No direct registry state manipulation outside command intent

---

## Benefits

- Clean separation between command logic and state management
- Strong consistency guarantees
- Eliminates duplicated cleanup logic
- Easy to extend with new context-aware commands
- Improves maintainability and testability of command layer

---

## Notes

- This user story depends on:
  - **US-6.1 – RoomRegistry**
  - **US-6.2 – PrivateChatRegistry**
- This implementation is a foundation for:
  - `/select`
  - `/list`
  - future context-aware commands
- Designed with **clarity and correctness** as top priorities