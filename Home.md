Welcome to the VCHAT-TALK-TEAM wiki!

Dưới đây là nội dung đã được chỉnh sửa và trình bày lại dưới dạng **Markdown** rõ ràng, đúng chuẩn:

---

# VCHAT-TALK-TEAM — SPRINT 3 (CHAT009)

---

## **1. Overview**

Cấu trúc dữ liệu dưới đây định nghĩa định dạng **JSON Message** được trao đổi giữa **Client** và **Server**.
Bao gồm các **Annotations** cần thiết cho việc ánh xạ dữ liệu (*Jackson*) và giảm thiểu boilerplate (*Lombok*).

---

## **2. Java Implementation Specification**

Để đảm bảo tính nhất quán, nên tuân thủ theo `MessageDTO` và các Annotation đã quy định.
Có thể xem qua file `MessageDTO` để biết thêm.
---

## **3. JSON Structure Reference (On the Wire)**

```json
{
  "type": "MESSAGE",
  "sender": "admin_user",
  "content": "Chào mừng bạn đến với VChatTalk!",
  "roomId": "room_general_01",
  "roomType": "PUBLIC",
  "timestamp": "2025-12-11T13:45:30.123Z"
}
```

---

## **4. Enum Definitions**

### **MessageType**

```java
public enum MessageType {
    JOIN,       // Người dùng vào phòng
    MESSAGE,    // Tin nhắn chat
    LEAVE       // Người dùng thoát phòng
}
```

### **RoomType**

```java
public enum RoomType {
    GLOBAL,     // Chat toàn hệ thống
    PUBLIC,     // Chat phòng công khai
    PRIVATE     // Chat mật/nhóm kín
}
```

---

## **5. Development Notes**

### **Dependencies Required**

* `org.projectlombok:lombok` — dùng cho `@Data`, `@Builder`, …
* `com.fasterxml.jackson.core:jackson-databind` — dùng cho `@JsonProperty`
* `com.fasterxml.jackson.datatype:jackson-datatype-jsr310` — xử lý tự động `Instant`

---

## **6. Timestamp Handling**

* **Server Side:**
  Luôn sử dụng `Instant.now()` để gán timestamp trước khi broadcast, đảm bảo thời gian đồng bộ (UTC).

* **Client Side:**
  Nhận chuỗi timestamp theo chuẩn **ISO-8601** (có hậu tố `Z`) và tự chuyển đổi về múi giờ của người dùng.

---

## **7. Null Safety**

* `content` có thể **null** nếu `type` là `JOIN` hoặc `LEAVE`.
* `roomId` có thể **null** nếu là chat **GLOBAL**.

---