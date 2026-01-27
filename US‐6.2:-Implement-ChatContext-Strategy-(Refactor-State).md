# US‑6.2 – ChatContext Strategy & Stateful Refactor Design Document

---

## 1. Goal of this refactor

This PR refactors the chat system from ad‑hoc state handling into a **stateful context architecture** with three explicit modes: `GLOBAL`, `PRIVATE`, and `ROOM`.  
It also standardizes connection **lifecycle management** so that user/session cleanup is centralized and less error‑prone, which reduces memory leak risk and keeps registries consistent.

***

## 2. Model & Context layer changes

### 2.1 `UserSession` as immutable with context

`UserSession` is refactored into an **immutable** value object and extended with a `ChatContext` field.  
Any state transition (e.g., from GLOBAL to PRIVATE) now creates a new `UserSession` instance instead of mutating an existing one, which avoids hidden side effects when multiple components share the same reference.

Effects:

- State transitions become explicit and easier to reason about.  
- Tests can assert on complete `UserSession` snapshots instead of tracking internal mutations.  

### 2.2 `ChatContext` enum

A new `ChatContext` enum defines three operational modes for a user:

- `GLOBAL`: user is in the global chat.  
- `PRIVATE`: user is in a private conversation with a specific target.  
- `ROOM`: user is in a named room.

This allows `ChatService` and commands to use a simple `switch(context)` for routing, instead of branching on multiple boolean flags or string states.

***

## 3. Registry layer changes

### 3.1 `UserRegistry`: physical vs logical identity

`UserRegistry` is refactored to clearly separate:

- **Physical identity**: WebSocket session ID.  
- **Logical identity**: username used in the chat domain.  

Key points:

- Previous behavior allowed an active session to overwrite/rename its username without logging out.  
- The PR fixes this by requiring a session to **logout before re‑registering** with a different username.  
- This prevents accidental overwrites and keeps the mapping between session IDs and usernames stable.

To support immutable `UserSession`, `UserRegistry` introduces `updateUser()`:

- `updateUser()` replaces an existing `UserSession` with a new one when context or other properties change.  
- No in‑place mutation is done inside the registry, which aligns with the immutable model.

### 3.2 `PrivateChatRegistry`: reverse index & disconnect cleanup

`PrivateChatRegistry` is optimized in two ways:

- A **reverse index** (`target -> senders`) is introduced so the system can find all senders targeting a given user in O(1) time instead of scanning all entries.  
- Automatic cleanup logic runs when a user disconnects:
  - All private‑chat mappings involving that user are removed.  
  - This avoids “orphan” entries and reduces memory leak risk over long‑running sessions.

There is dedicated test coverage (`PrivateChatRegistryTest`) to validate both the reverse index behavior and the cleanup on disconnect.

***

## 4. Service & WebSocket handler responsibilities

### 4.1 `ChatService`: pure routing by context

`ChatService` is updated so that message routing is driven by `ChatContext`:

- On incoming messages, `ChatService` checks the user’s context and routes accordingly:
  - `GLOBAL`: broadcast to all participants in global scope.  
  - `PRIVATE`: deliver to the correct private counterpart(s) using `PrivateChatRegistry`.  
  - `ROOM`: deliver to members of the selected room.

The method now uses `switch(context)` instead of nested `if/else`, making routing logic clearer and easier to extend if new contexts are added.  
Importantly, cleanup/side‑effects (like removing users) have been removed from `ChatService`, so it now behaves as **pure business logic** without lifecycle responsibilities.

A small bugfix is also included to ensure user counts are updated correctly when users leave, keeping “online” metrics in sync with actual registry state.

### 4.2 `ChatWebSocketHandler`: centralized lifecycle management

`ChatWebSocketHandler` becomes the single place for connection lifecycle management:

- `afterConnectionClosed` is the central hook for cleanup, now responsible for:
  - `removeUser`  
  - `removeSession`  
  - `leaveRoom` (added in a follow‑up commit)  
- Disconnect handling is hardened so that:
  - Even abnormal disconnects ensure associated user, private chat, and room memberships are cleaned up.  
  - This significantly reduces the chance of registry entries surviving after a session is gone.

A dedicated commit (“harden disconnect lifecycle, private chat cleanup, and restore critical test coverage”) extends tests to cover edge cases for disconnect flows and cleanup semantics.

***

## 5. Command changes (`SelectCommand`, `LeaveCommand`)

### 5.1 `SelectCommand`: enter PRIVATE context

`SelectCommand` is updated so that when a user selects a private target (e.g. `/select @user`), it:

- Sets the user’s `ChatContext` to `PRIVATE` via a new immutable `UserSession`.  
- Registers the mapping in `PrivateChatRegistry` so subsequent messages can be routed to the target efficiently.  

This ties the user’s runtime context directly to command usage.

### 5.2 `LeaveCommand`: reset to GLOBAL and cleanup

`LeaveCommand` now resets the user’s context back to `GLOBAL` when the user leaves a private conversation or room.  
It also cleans related private/room targets so that no stale mappings remain in `PrivateChatRegistry` or room membership structures.

Together, these two commands formalize the “enter private/room” and “return to global” flows at the domain level, rather than relying on ad‑hoc state toggles.

***

## 6. Testing and quality assurance

Tests are updated to match the new architecture and to guard against the failure modes that motivated this refactor.

- **Unit tests**:
  - `ChatServiceTest` verifies routing behavior for all contexts (`GLOBAL`, `PRIVATE`, `ROOM`) and the updated user count logic when users leave.  
  - `UserRegistryTest` covers registration, logout, `updateUser()`, and the bugfix preventing username overwrite by active sessions.

- **Private chat tests**:
  - `PrivateChatRegistryTest` validates the reverse index (`target -> senders`) and ensures mappings are cleaned up on disconnect.

- **Command & integration tests**:
  - `CommandIntegrationTest` is adjusted to reflect the actual initialization flow: Physical session → Logical username → Register.  
  - `SelectCommandTest` and `LeaveCommandTest` confirm that executing commands correctly updates `ChatContext` and registry state.

- **Edge‑case coverage**:
  - Tests explicitly check race‑like scenarios, potential memory leaks from missing cleanup, and frequent context switching between `GLOBAL`, `PRIVATE`, and `ROOM`.

***

## 7. High‑level architecture after the refactor

At a high level, the system now works as follows:

1. **Connection established**  
   - `ChatWebSocketHandler` creates a physical WebSocket session and registers it in `UserRegistry` as a physical identity.

2. **Username registration**  
   - The client registers a username; `UserRegistry` binds physical (session ID) to logical (username).  
   - A `UserSession` instance is created with default `ChatContext.GLOBAL`.

3. **Commands drive context**  
   - `SelectCommand` transitions the context to `PRIVATE` and updates `PrivateChatRegistry`.  
   - `LeaveCommand` resets back to `GLOBAL` and removes private/room mappings.

4. **Message flow**  
   - `ChatService` receives the message plus the current `ChatContext`.  
   - It routes the message to global, private, or room targets using the appropriate registry lookups.

5. **Disconnect**  
   - `ChatWebSocketHandler.afterConnectionClosed` performs all cleanup:
     - Removes the user and session from registries.  
     - Calls `leaveRoom` and cleans private chat mappings.  
   - This ensures no registry state survives longer than its owning connection.