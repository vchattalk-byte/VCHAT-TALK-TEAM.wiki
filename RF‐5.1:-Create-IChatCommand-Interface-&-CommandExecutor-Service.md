# RF-5.1 – Introduce Command Strategy & CommandExecutor
Sprint 5

This document describes the architectural foundation work completed in Sprint 5 for  
**RF-5.1: Create ChatCommand Interface & CommandExecutor Service**.

---

## 🎯 Objective

- Remove switch-case logic used for chat command handling
- Introduce **Strategy Pattern** for command execution
- Decouple WebSocket layer from command business logic
- Enforce **Open/Closed Principle** for adding new commands
- Improve testability and enable parallel team development

---

## ❌ Before Refactor

Before RF-5.1, chat command handling suffered from the following issues:

- Command logic (`/help`, `/list`, `/select`, …) was:
  - Embedded directly in `ChatWebSocketHandler`
  - Implemented using a large switch-case block (~45 lines)
- Adding a new command required:
  - Modifying the WebSocket handler
  - Increasing merge conflict risk
- Commands could not be:
  - Unit-tested in isolation
  - Developed independently by different developers
- Strong coupling between:
  - WebSocket infrastructure
  - Command business logic

This design violated:
- Open/Closed Principle
- Single Responsibility Principle
- Clean Architecture boundaries

---

## ✅ After Refactor

After applying RF-5.1:

- Each command is implemented as an independent class
- No switch-case logic is required for command execution
- Commands are:
  - Auto-registered via Spring
  - Executed dynamically through a central executor
- The WebSocket layer is fully decoupled from:
  - Command implementation details
  - Command quantity and behavior

RF-5.1 establishes a scalable and extensible command execution foundation.

---

## 🧩 New Core Components

### 1. ChatCommand Interface

**Responsibility:**

- Define a unified contract for all chat commands
- Act as the Strategy interface in the command execution flow

```java
public interface IChatCommand {
    CommandType getType();
    void execute(WebSocketSession session, CommandResult result) throws IOException;
}
```
**Each command:**

- Represents exactly one `CommandType`
- Encapsulates its own execution logic
- Is independently testable

---

## 2. CommandExecutor Service

**Responsibility:**

- Maintain a registry of all available `ChatCommand` implementations
- Delegate execution based on `CommandType`
- Serve as the single entry point for command execution

```java
@Service
public class CommandExecutor {
    private final Map<CommandType, IChatCommand> commandRegistry;

    public CommandExecutor(List<IChatCommand> commands) {
        this.commandRegistry = commands.stream().collect(Collectors.toMap(IChatCommand::getType, Function.identity()));
    }
    public void execute(WebSocketSession session, CommandResult result)throws IOException{
        commandRegistry.getOrDefault(result.getType(),commandRegistry.get(CommandType.UNKNOWN)).execute(session,result);
    }
    public IChatCommand getCommand(CommandType type){
        return commandRegistry.get(type);
    }
}

```

