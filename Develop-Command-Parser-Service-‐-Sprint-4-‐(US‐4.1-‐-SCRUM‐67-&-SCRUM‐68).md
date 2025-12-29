# Sprint 4 – Command Parser Service (SCRUM-67 & SCRUM-68)

This document describes the implementation of the **Command Parser Service** developed in Sprint 4, covering Jira tasks **SCRUM-67** and **SCRUM-68**.

The purpose of this component is to analyze raw chat input and classify it as a command or a normal message, serving as a foundation for private messaging and routing logic in later sprints.

---

## SCRUM-67 – Create CommandParser Service

### Objective

Introduce a dedicated service responsible for parsing raw text input from chat messages before any routing or WebSocket handling logic is applied.

### Description

A standalone `CommandParserService` is created to encapsulate all command parsing responsibilities.  
The service is designed to be **stateless**, reusable, and independent from WebSocket or session-related concerns.

### Scope

**In Scope:**
- Create `CommandParserService` as a Spring `@Service`
- Provide a single public method to parse raw text input
- Return a structured parsing result instead of raw strings

**Out of Scope:**
- WebSocket handler integration
- Message routing or session lookup
- User existence validation
- Client-side rendering

### Result

- Parsing logic is centralized in one service
- Higher-level components can rely on structured parsing output
- Improves separation of concerns and maintainability

---

## SCRUM-68 – Implement Regex Command Detection

### Objective

Implement reliable command detection using regular expressions to distinguish supported commands from normal text.

### Description

Regex-based matching is used to identify commands that start with `/` and extract command-specific parameters.  
This ensures strict and deterministic command parsing behavior.

### Supported Commands (Sprint 4)

- `/select <username>`

### Detection Rules

- Inputs not starting with `/` are treated as normal messages
- Inputs matching supported command patterns are classified accordingly
- Inputs starting with `/` but not matching any known pattern are treated as invalid commands

### Scope

**In Scope:**
- Define regex patterns for supported commands
- Extract command arguments using capture groups
- Classify parsing results based on regex matching

**Out of Scope:**
- Command execution logic
- Message delivery or routing
- Error rendering on client side

### Result

- Accurate and deterministic command detection
- Reduced risk of malformed or partial command parsing
- Clear distinction between valid commands, normal messages, and invalid commands

---

## SCRUM-69 – Handle Invalid or Unsupported Commands

### Objective

Implement logic to properly handle **invalid or unsupported commands** in the Command Parser Service, ensuring clear user feedback and preventing incorrect command processing.

### Description

When user input starts with `/` but does **not match any supported command pattern**, the system classifies it as an **invalid command**.  
Instead of treating such input as a normal message, the parser returns a structured error result that can be handled by higher-level components.

This guarantees predictable behavior and improves user experience by explicitly notifying users of incorrect command usage.

### Behavior Rules

- Inputs starting with `/`:
  - If matching a supported command → classified as a valid command
  - If not matching any supported command → classified as an invalid command
- Invalid commands:
  - Are **not** processed as normal chat messages
  - Trigger an error response indicating unsupported or incorrect command usage

### Scope

**In Scope:**
- Detect commands starting with `/` that do not match known patterns
- Return a parsing result indicating an invalid command
- Provide a clear error message for invalid commands

**Out of Scope:**
- Client-side error display
- Command execution logic
- Message routing or WebSocket handling
- Localization or UI formatting of error messages

### Result

- Users receive clear feedback for incorrect or unsupported commands
- Invalid commands are prevented from entering normal message flow
- Command parsing behavior is deterministic and robust
- Improves overall reliability of the Command Parser Service