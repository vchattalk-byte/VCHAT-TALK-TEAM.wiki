# 📘 Refactoring Report: Chat Command System

## 1. Executive Summary
This document details the architectural refactoring of the `VChatTalk` command handling system.
The primary objective was to transition from a monolithic `switch-case` structure to a **Strategy Design Pattern**. This change ensures the application adheres to **SOLID principles** (specifically Open/Closed and Single Responsibility), improving scalability, maintainability, and testability.

## 2. Architecture Overview

### The Strategy Pattern Implementation
We decoupled the command processing logic from the WebSocket Handler. The flow is now centralized through a dispatcher.

**Data Flow:**
`User Input` ➔ `ChatWebSocketHandler` ➔ `CommandExecutor` ➔ `CommandParser` ➔ `Specific Command Impl` ➔ `Response`



### Key Components

#### 2.1. Command Parser (`CommandParserService`)
* **Role:** Validates and splits raw text into **Command Type** and **Arguments**.
* **Logic:** Uses strict Regex `^(/[a-zA-Z0-9]+)(?:\\s+(.*))?$`.
* **Benefit:** Separates parsing logic from business logic. Handles edge cases (extra spaces, null inputs) robustly.

#### 2.2. Command Executor (`CommandExecutor`)
* **Role:** The Central Dispatcher.
* **Mechanism:** Auto-registers all beans implementing `IChatCommand` into a Map at startup.
* **Safety:** Implements **Fail-Fast** logic (throws `IllegalStateException` if duplicate command types are detected during initialization).

#### 2.3. Rich Enum (`CommandType`)
* **Improvement:** Converted standard Enum to a Rich Enum containing `prefix` and `description`.
* **Performance:** Implemented a `static HashMap` for **O(1) lookup performance** (Case-Insensitive), replacing the previous O(n) loop.

#### 2.4. Centralized Constants (`MessageConstants`)
* **Role:** Single Source of Truth for all String literals and ANSI Color codes.
* **Impact:** Eliminated "Magic Strings" (e.g., `USER_ANONYMOUS`, error messages) across the codebase.

---

## 3. Implemented Commands

All commands now implement the `IChatCommand` interface.

| Command | Usage | Key Logic / Refactoring Notes |
| :--- | :--- | :--- |
| **Login** | `/login <name>` | Validates alphanumeric regex (3-20 chars). Checks for duplicate usernames. |
| **Select** | `/select <name>` | **Validation:** Rejects usernames containing spaces. Checks if target is online/registered. |
| **List** | `/list` | **Filter:** Explicitly hides users matching `MessageConstants.USER_ANONYMOUS`. |
| **Leave** | `/leave` | safely removes the user from private chat mode. |
| **Help** | `/help` | **Dynamic:** Auto-generates the list based on `CommandType` enum (excluding internal types like NONE/UNKNOWN). |
| **Exit** | `/exit` | **Fix:** Resolved "Goodbye, null!" bug by validating user session before broadcasting. |
| **Unknown** | N/A | Handles invalid commands or regex mismatches gracefully. |

---

## 4. Quality Assurance (Testing)

The refactoring is backed by a comprehensive **JUnit 5** and **Mockito** test suite covering **100% of the business logic**.

### Test Suite Breakdown
* **`CommandParserServiceTest`**:
    * Verifies Regex accuracy.
    * Tests edge cases: Empty strings, nulls, only slashes, extra whitespace.
* **`CommandExecutorTest`**:
    * Ensures correct routing of commands.
    * Verifies the `IllegalStateException` on duplicate command registration.
* **Command Implementation Tests** (`SelectCommandTest`, `LoginCommandTest`, etc.):
    * Mocked `SessionRegistry` to simulate Online/Offline users.
    * Verified strict argument validation.
    * Verified correct System/Error responses.

---

## 5. Recent Fixes (Code Review Compliance)

The following improvements were made based on the latest Code Review:
1.  **Observability:** Added `WARN` logs in `SystemResponseSender` to prevent "Silent Failures" when sending messages to closed sessions.
2.  **Maintainability:** Replaced hardcoded `"Anonymous"` strings with `MessageConstants.USER_ANONYMOUS`.
3.  **Robustness:** `HelpCommand` now explicitly excludes `NONE` and `UNKNOWN` types to prevent internal commands from leaking to the UI.
4.  **Documentation:** Added JavaDocs clarifying the use of `HashMap` (mapping String keys) vs `EnumMap` in `CommandType`.

---

## 6. Developer Guide: How to add a new Command

To add a new feature (e.g., `/kick`), follow the **Open/Closed Principle**:

1.  **Step 1:** Add the type to `CommandType.java`.
    ```java
    KICK("/kick", "Kick a user from the server"),
    ```
2.  **Step 2:** Create `KickCommand.java` implementing `IChatCommand`.
    ```java
    @Component
    public class KickCommand implements IChatCommand {
        // Implement getType() and execute()
    }
    ```
3.  **Step 3:** Done! The `CommandExecutor` will automatically pick it up. No need to modify existing handler code.

---

**Author:** TQT279
**Refactored Date:** Jan 2026