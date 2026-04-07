# Real-time Patterns: WebSocket & Server-Sent Events

## When to Use Real-time

✅ **Use WebSocket when:**

- Two-way communication needed (server ↔ client)
- Chat applications, multiplayer games, collaborative tools
- High-frequency updates (collaborations, gaming)
- Persistent connections preferred
- Bidirectional event handling

✅ **Use Server-Sent Events (SSE) when:**

- One-way: Server → Client updates only
- Simple push notifications, live feeds
- Automatic reconnection desired
- Works better with HTTP proxies/firewalls
- Easier to implement initially

## WebSocket Pattern (Express + Socket.IO)

### Server Setup

```javascript
// app.js
const express = require("express");
const http = require("http");
const socketIO = require("socket.io");
const cors = require("cors");

const app = express();
const server = http.createServer(app);
const io = socketIO(server, {
  cors: { origin: process.env.FRONTEND_URL },
});

// Authentication middleware for WebSocket
io.use((socket, next) => {
  const token = socket.handshake.auth.token;
  try {
    const decoded = verifyToken(token);
    socket.userId = decoded.userId;
    next();
  } catch (err) {
    next(new Error("Authentication failed"));
  }
});

// Connection handler
io.on("connection", (socket) => {
  console.log(`User ${socket.userId} connected`);

  // Join a chat room
  socket.on("join-chat", (chatId) => {
    socket.join(`chat:${chatId}`);
    io.to(`chat:${chatId}`).emit("user-joined", {
      userId: socket.userId,
      timestamp: new Date(),
    });
  });

  // Handle incoming messages
  socket.on("send-message", async (data) => {
    try {
      const { chatId, message } = data;

      // Save to database
      const msg = await messageService.createMessage({
        chatId,
        userId: socket.userId,
        content: message,
      });

      // Broadcast to chat room
      io.to(`chat:${chatId}`).emit("message-received", {
        id: msg.id,
        userId: socket.userId,
        content: msg.content,
        timestamp: msg.createdAt,
      });
    } catch (error) {
      socket.emit("error", { message: error.message });
    }
  });

  // Handle typing indicator
  socket.on("typing", (chatId) => {
    io.to(`chat:${chatId}`).emit("user-typing", {
      userId: socket.userId,
    });
  });

  // Disconnect handler
  socket.on("disconnect", () => {
    console.log(`User ${socket.userId} disconnected`);
  });
});

server.listen(3000);
```

### Frontend (React) WebSocket Client

```javascript
// services/socket.js
import io from "socket.io-client";

let socket;

export function initSocket(token) {
  socket = io(process.env.REACT_APP_API_URL, {
    auth: { token },
  });

  socket.on("connect", () => console.log("Connected"));
  socket.on("disconnect", () => console.log("Disconnected"));
  socket.on("error", (err) => console.error("Socket error:", err));

  return socket;
}

export function getSocket() {
  return socket;
}

export function chatJoinRoom(chatId) {
  socket.emit("join-chat", chatId);
}

export function chatSendMessage(chatId, message) {
  socket.emit("send-message", { chatId, message });
}

export function onMessageReceived(callback) {
  socket.on("message-received", callback);
}

export function onUserJoined(callback) {
  socket.on("user-joined", callback);
}

export function onUserTyping(callback) {
  socket.on("user-typing", callback);
}
```

### React Chat Component

```javascript
// components/ChatWindow.jsx
import { useEffect, useState } from "react";
import {
  chatJoinRoom,
  chatSendMessage,
  onMessageReceived,
  onUserTyping,
} from "../services/socket";

function ChatWindow({ chatId }) {
  const [messages, setMessages] = useState([]);
  const [message, setMessage] = useState("");
  const [typingUsers, setTypingUsers] = useState([]);

  useEffect(() => {
    chatJoinRoom(chatId);

    // Listen for new messages
    onMessageReceived((msg) => {
      setMessages((prev) => [...prev, msg]);
    });

    // Listen for typing indicators
    onUserTyping(({ userId }) => {
      setTypingUsers((prev) => {
        if (!prev.includes(userId)) {
          return [...prev, userId];
        }
        return prev;
      });
      // Auto-remove after 2 seconds
      setTimeout(() => {
        setTypingUsers((prev) => prev.filter((id) => id !== userId));
      }, 2000);
    });
  }, [chatId]);

  const handleSendMessage = () => {
    if (message.trim()) {
      chatSendMessage(chatId, message);
      setMessage("");
    }
  };

  return (
    <div className="chat-window">
      <div className="messages">
        {messages.map((msg) => (
          <div key={msg.id} className="message">
            <strong>{msg.userId}</strong>: {msg.content}
            <small>{msg.timestamp}</small>
          </div>
        ))}
        {typingUsers.length > 0 && (
          <div className="typing">{typingUsers.join(", ")} typing...</div>
        )}
      </div>
      <div className="input-area">
        <input
          value={message}
          onChange={(e) => setMessage(e.target.value)}
          onKeyPress={(e) => e.key === "Enter" && handleSendMessage()}
          placeholder="Type a message..."
        />
        <button onClick={handleSendMessage}>Send</button>
      </div>
    </div>
  );
}

export default ChatWindow;
```

## Server-Sent Events (SSE) Pattern

### Express Server

```javascript
// routes/notifications.js
app.get("/api/notifications/stream", authMiddleware, (req, res) => {
  const userId = req.user.id;

  // Set headers for SSE
  res.setHeader("Content-Type", "text/event-stream");
  res.setHeader("Cache-Control", "no-cache");
  res.setHeader("Connection", "keep-alive");
  if (req.headers.origin) {
    res.setHeader("Access-Control-Allow-Origin", req.headers.origin);
  }

  // Send initial connection message
  res.write(":connected\n\n");

  // Store this response for sending events later
  const client = {
    userId,
    res,
    disconnected: false,
  };
  connectedClients.push(client);

  // Handle client disconnect
  req.on("close", () => {
    client.disconnected = true;
    connectedClients = connectedClients.filter((c) => c !== client);
  });
});

// Function to broadcast notifications
function sendNotification(userId, notification) {
  const client = connectedClients.find(
    (c) => c.userId === userId && !c.disconnected,
  );
  if (client) {
    client.res.write(`data: ${JSON.stringify(notification)}\n\n`);
  }
}

// Example: Send notification on new message
messageService.on("message-created", (msg) => {
  sendNotification(msg.recipientId, {
    type: "new-message",
    data: msg,
  });
});
```

### React Frontend (SSE)

```javascript
// hooks/useSSE.js
import { useEffect, useState } from "react";

export function useNotifications() {
  const [notifications, setNotifications] = useState([]);

  useEffect(() => {
    const eventSource = new EventSource("/api/notifications/stream");

    eventSource.onmessage = (event) => {
      try {
        const notification = JSON.parse(event.data);
        setNotifications((prev) => [...prev, notification]);
      } catch (error) {
        console.error("Failed to parse notification:", error);
      }
    };

    eventSource.onerror = () => {
      console.error("SSE connection error");
      eventSource.close();
    };

    return () => eventSource.close();
  }, []);

  return notifications;
}
```

### React Component Using SSE

```javascript
// components/NotificationCenter.jsx
import { useNotifications } from "../hooks/useSSE";

function NotificationCenter() {
  const notifications = useNotifications();

  return (
    <div className="notifications">
      {notifications.map((notif, idx) => (
        <div key={idx} className="notification">
          <strong>{notif.type}</strong>: {JSON.stringify(notif.data)}
        </div>
      ))}
    </div>
  );
}

export default NotificationCenter;
```

## Real-time Broadcast Patterns

### Broadcast to All Clients

```javascript
// New product notification sent to all connected clients
io.emit("product-updated", {
  productId: product.id,
  price: product.price,
});
```

### Broadcast to Specific Room

```javascript
// Notify all in a project
io.to(`project:${projectId}`).emit("task-created", task);
```

### Broadcast to Specific User

```javascript
// Notify a specific user
io.to(`user:${userId}`).emit("payment-received", payment);
```

### One-to-One Messaging

```javascript
socket.on("direct-message", ({ toUserId, message }) => {
  socket.to(`user:${toUserId}`).emit("direct-message", {
    fromUserId: socket.userId,
    message,
    timestamp: new Date(),
  });
});
```

## Real-time Challenges & Solutions

| Challenge                            | Solution                                                        |
| ------------------------------------ | --------------------------------------------------------------- |
| Clients out of sync                  | Send full state on connect, delta updates after                 |
| Missed events                        | Queue events in database/Redis; persist state                   |
| Network interruptions                | Auto-reconnect with backoff; queue offline actions              |
| Scalability (multiple app instances) | Use Redis pub/sub or message broker                             |
| Memory leaks                         | Unsubscribe from events on unmount                              |
| Security                             | Validate auth on connection; check permissions before broadcast |

### Redis Pub/Sub for Multiple Servers

```javascript
// server1.js
const redis = require("redis");
const publisher = redis.createClient();

// When event occurs, publish to all servers
await publisher.publish(
  "events",
  JSON.stringify({
    type: "task-created",
    taskId: task.id,
  }),
);
```

```javascript
// server2.js (different process)
const subscriber = redis.createClient();

subscriber.subscribe("events", (message) => {
  const event = JSON.parse(message);

  // Broadcast to connected clients on this server
  io.emit(event.type, event);
});
```

---

Return to [Fullstack Development Skill](../SKILL.md)
