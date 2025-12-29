# CLI Test Client – Supported Commands & Message Format

## Supported Commands

The CLI test client supports the following commands:

### `/join <username>`

Registers the user in the chat system.

- Sends a JSON message with type `JOIN`
- Sets the local username context

**Example:**
```text
/join alice
````

---

### `/send <message>`

Sends a chat message to the server.

* Requires the user to join first
* Wraps the message into a JSON payload
* Uses the official message schema

**Example:**

```text
/send Hello everyone
```

---

### `/exit`

Exits the chat session.

* Sends a `LEAVE` message to the server (if joined)
* Closes the WebSocket connection gracefully

---

## Message Format

All outgoing messages are sent in **JSON format** that matches the server-side `MessageDTO` contract.

### JOIN Message

```json
{
  "type": "JOIN",
  "sender": "<username>"
}
```

### MESSAGE

```json
{
  "type": "MESSAGE",
  "sender": "<username>",
  "content": "<text>"
}
```

### LEAVE Message

```json
{
  "type": "LEAVE",
  "sender": "<username>"
}
```

This ensures:

* Compatibility with real clients
* Reliable backend testing
* No dependency on hardcoded or ad-hoc formats

---

## Incoming Message Display

Incoming messages from the server are printed in a readable format:

```text
Sender: <username> — Content: <message> — Time: hh:mm:ss
```

This format allows testers to:

* Easily verify sender identity
* Confirm message content
* Validate server-generated timestamps

---

## Error Handling

* The client validates required states
  (e.g. `/send` before `/join` is not allowed)
* User-friendly error messages are printed to the console
* WebSocket connection errors are handled and reported clearly
