# US-6.1 – Create RoomRegistry

This document describes the design and implementation of **US-6.1 – Create RoomRegistry**, which introduces a backend component responsible for managing chat rooms and enforcing strict room membership rules.

---

## User Story

**As a backend system,**  
**I want** to manage chat rooms and their memberships in a consistent and thread-safe manner,  
**so that** each user session can join, leave, and switch rooms without causing inconsistent state or race conditions.

---

## Business Requirements

- Each WebSocket session can belong to **exactly one room at a time**
- Joining a new room must automatically remove the session from its previous room
- Rooms are created dynamically when the first session joins
- Rooms are removed automatically when the last session leaves
- Room membership state must remain consistent under concurrent access
- No partially-updated or intermediate room state must be observable

---

## Scope

### In Scope

- Room lifecycle management (create / delete)
- Room membership tracking
- Enforcing the single-room-per-session invariant
- Thread-safe access and mutation
- Backend-only logic, independent of transport layer

### Out of Scope

- Message broadcasting
- Command parsing (`/join`, `/leave`)
- WebSocket connection lifecycle handling
- User authentication or identity validation

---

## Technical Design

### Core Component

- **Class:** `org.example.VChatTalk.util.RoomRegistry`
- **Role:** Acts as the **single source of truth** for all room membership data

This component is designed to be independent, deterministic, and safe under concurrent access.

---

## Data Model

```java
// Room ID -> Set of Session IDs
ConcurrentHashMap<String, Set<String>> roomSessions;

// Session ID -> Room ID (Primary Index)
ConcurrentHashMap<String, String> sessionRoomIndex;
````

---

## Design Rationale

* `sessionRoomIndex` is treated as the **primary index**
* `roomSessions` is a derived structure for efficient room-based lookups
* Ensures strict invariant enforcement and predictable cleanup
* Prevents sessions from ever existing in multiple rooms simultaneously

---

## Invariants

* A session can belong to **only one room**
* A session must never exist in multiple rooms at the same time
* No partially-updated room state is observable

---

## Concurrency Model

* All public methods are declared `synchronized`
* Compound operations across internal data structures are atomic
* Uses:

  * `ConcurrentHashMap`
  * `ConcurrentHashMap.newKeySet()`
* Prioritizes correctness and consistency over raw performance

---

## Core Operations

### Join Room

* Validates room ID format (must start with `#`)
* Automatically removes the session from its previous room
* Creates the room if it does not already exist

### Leave Room

* Removes the session from the specified room
* Deletes the room if it becomes empty

### Leave Current Room

* Convenience method to leave the session’s current room
* Simplifies higher-level command logic

---

## Lookup Operations

* Retrieve all members of a room
* Retrieve the current room of a session

---

## Benefits

* Strong invariant enforcement
* No race conditions under concurrent access
* Clear separation of responsibilities
* Easy to reason about and maintain
* Solid foundation for room-based chat features

---

## Notes

* This component is independent of WebSocket and messaging layers
* Used by room-related commands in later user stories
* Designed with **correctness as the top priority**

