# US-4.3: Route Non-Command Messages to Selected Private Target

## Overview
This user story defines how the chat server routes **non-command messages** to a **selected private target**.  
Once a user selects another user using `select <username>`, all subsequent messages that do not start with a command prefix (`/`) are treated as **private messages** and routed only to that target.

This behavior enables seamless 1-on-1 conversations without repeating commands.

---

## User Story
**As a backend developer**,  
I want the routing engine to send non-command messages to the currently selected private target,  
so that users can chat privately after running `select <username>` without repeating commands.

---

## Functional Description

### Private Message Routing
- Any input **not starting with `/`**
- And having a valid `targetUsername` in session context  
→ is treated as a **private message**

The message:
- Is routed **only** to the target user’s WebSocket session
- Is **not broadcast globally**

---

### Fallback Behavior (No Target Selected)
If a user sends a non-command message **without selecting a private target**:
- The message is **not silently dropped**
- The server responds with a **yellow system hint**, for example:  
  `Use /select <username> to start a private chat`

---

### Formatting Rules
- **Receiver (target user)** sees the private message in **green**
- **Sender** sees a **cyan self-echo**
- **System hints** are displayed in **yellow**
- **Errors** (e.g. target offline) are displayed in **red**

---

### Target Offline Handling
If the selected private target:
- Disconnects
- Or becomes unavailable between messages  

Then:
- The routing engine detects the missing session
- Message delivery fails gracefully
- The sender receives a **red “User Offline”** error

---

## Acceptance Criteria

| ID  | Scenario | Given | When | Then |
|-----|----------|-------|------|------|
| AC1 | Route non-command message to selected target | I have successfully selected `<target>` using `select <target>` | I send a message that does not start with `/` | The routing engine looks up `targetUsername` from the session registry and sends the message only to the target’s WebSocket session |
| AC2 | Behavior when no private target is selected | I am connected and have no valid private target selected | I send a message that does not start with `/` | The server does not drop the message silently and responds with a yellow system hint (e.g. “Use /select <username> to start a private chat”) |
| AC3 | Color formatting for private messages | A private message is successfully routed from User A to User B | User B receives the message | The message is displayed in green, and User A receives a cyan self-echo |
| AC4 | Target goes offline during private chat | I have a private target selected | I send another non-command message after the target disconnects | The routing engine detects that the target session is unavailable and returns a red “User Offline” error |
| AC5 | Stability under concurrency | Multiple pairs of users are sending private messages concurrently | Messages are exchanged at the same time | Each private message is routed correctly without crashes or message mixing |

---

## Out of Scope
- Command parsing logic (`CHAT-013`)
- Group chat, rooms, or global broadcast routing
- Message persistence or chat history

---

## Notes
- This user story depends on a session registry that maps:
  - `sessionId → username`
  - `sessionId → targetUsername`
- Private routing logic must not interfere with system messages or command handling.
