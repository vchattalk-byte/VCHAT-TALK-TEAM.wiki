# Feature Documentation: CHAT-014A (US-4.2)

## 📌 Overview

- **Feature Name:** Maintain per-session private chat target
- **User Story:** US-4.2
- **Status:** ✅ Completed
- **Date:** 2025-12-25
- **Context:** This feature manages the **state** of private chat sessions. It allows users to select a target user for 1-on-1 messaging using the `/select` command.

---

## 📋 Acceptance Criteria & Status

| ID      | Criteria                                                                                                           | Status      | Implementation Details                                                                           |
| :------ | :----------------------------------------------------------------------------------------------------------------- | :---------- | :----------------------------------------------------------------------------------------------- |
| **AC1** | **Set valid private target**<br>Validate existence/online status → Store in registry → Send confirmation (Yellow). | ✅ **PASS** | Implemented in `ChatWebSocketHandler`. Validates `isUserRegistered` & `isUserOnline`.            |
| **AC2** | **Invalid or offline target**<br>Send error message (Red) if target invalid → Keep old context unchanged.          | ✅ **PASS** | Returns error immediately; `setTarget` is never called, preserving previous state.               |
| **AC3** | **Clear context on disconnect**<br>Target disconnects → Notify source user → Clear source's context.               | ✅ **PASS** | `afterConnectionClosed` identifies followers via `getSessionsTargeting` and resets their target. |
| **AC4** | **Thread-safe session state**<br>Handle concurrent selection without race conditions.                              | ✅ **PASS** | Uses `ConcurrentHashMap` and `synchronized` blocks in `SessionRegistry`.                         |

> **Note:** Actual message routing (delivering the message to the target) is handled in **US-4.3**.

---

## 🛠 Technical Implementation

### 1. Handler Layer (`ChatWebSocketHandler.java`)

The handler processes the `/select <username>` command with strict validation rules:

- **Security Check:** Prevents "Anonymous" (unregistered) users from using the command.
- **Self-Chat Prevention:** Users cannot target themselves.
- **Disconnect Logic:**
  - When User A disconnects, the system performs a **Reverse Lookup** to find all users currently targeting A.
  - It notifies those users ("Private chat ended") and removes their target to prevent sending messages into a void.

### 2. Data Layer (`SessionRegistry.java`)

We introduced a robust, thread-safe mechanism to store session states:

- **Target Map:** `ConcurrentHashMap<String, String> sessionTargets` maps `SessionID` → `TargetUsername`.
- **Atomic Registration:** A new `synchronized boolean tryRegisterUser(...)` method prevents Race Conditions where two users could claim the same username simultaneously.
- **Reverse Lookup:** `getSessionsTargeting(String targetUsername)` efficiently retrieves all session IDs currently chatting with a specific user.

---

## 🛡️ Key Refactoring & Improvements

During implementation, the following technical debts were addressed:

### A. Concurrency Safety

- **Issue:** Previous logic checked `containsValue` and then `put` in two separate steps, allowing race conditions.
- **Fix:** Encapsulated logic into a single `synchronized` method `tryRegisterUser`.

### B. Memory Leak Prevention

- **Issue:** When a user disconnected, their session target mappings remained in memory.
- **Fix:** Implemented bidirectional cleanup in `afterConnectionClosed`. Both the leaver's target and the followers' targets are removed.

### C. Null Safety

- **Issue:** `ConcurrentHashMap` throws `NullPointerException` if keys/values are null.
- **Fix:** Added defensive checks (`if sessionId == null`) in `getTarget`, `isUserOnline`, and `findSessionById`.

### D. Standardization

- **Improvement:** All system messages, logs, and comments were standardized to **English** to ensure consistency and professionalism.

---

## 🧪 Testing & Verification

Comprehensive Unit Tests were written to ensure 100% coverage of the Acceptance Criteria.

### Test Suite: `ChatWebSocketHandlerTest`

| Test Case                        | Scenario                              | Verifies     |
| :------------------------------- | :------------------------------------ | :----------- |
| `testSelect_ValidOnlineUser...`  | User selects valid target             | **AC1**      |
| `testSelect_OfflineUser...`      | User selects offline target           | **AC2**      |
| `testSelect_UnregisteredUser...` | Anonymous user attempts select        | **Security** |
| `testDisconnect_ShouldNotify...` | Target disconnects, follower notified | **AC3**      |

### Test Suite: `SessionRegistryTest`

| Test Case                  | Scenario                        | Verifies       |
| :------------------------- | :------------------------------ | :------------- |
| `testTargetLifecycle`      | Set, Get, and Remove operations | **AC4**        |
| `testEdgeCases_NullInputs` | Null inputs for map keys        | **Robustness** |
| `testGetSessionsTargeting` | Finding who is targeting whom   | **Logic**      |

### Test Suite: `ChatServiceTest`

| Test Case                     | Scenario                         | Verifies        |
| :---------------------------- | :------------------------------- | :-------------- |
| `testHandleJoin_Duplicate...` | Simulate race condition (mocked) | **Concurrency** |

---

## 📂 File Inventory

The following files were modified or created:

1.  `src/main/java/org/example/VChatTalk/handler/ChatWebSocketHandler.java`
2.  `src/main/java/org/example/VChatTalk/util/SessionRegistry.java`
3.  `src/main/java/org/example/VChatTalk/service/ChatService.java`
4.  `src/test/java/org/example/VChatTalk/handler/ChatWebSocketHandlerTest.java`
5.  `src/test/java/org/example/VChatTalk/util/SessionRegistryTest.java`
6.  `src/test/java/org/example/VChatTalk/service/ChatServiceTest.java`
