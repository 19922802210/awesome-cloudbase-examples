[中文](./README.md) | English

# WebSocket Example

This is a simple WebSocket server and client example that shows how to implement real-time communication with Node.js and WebSocket technology.

## 📁 Project structure

```
websockets/
├── server.js              # WebSocket 服务端
├── client.js              # Node.js 命令行客户端
├── client-browser.html    # 浏览器客户端
├── package.json           # 项目配置文件
└── README.md             # 说明文档
```

## 🚀 Quick start

### 1. Install dependencies

```bash
cd websockets
npm install
```

### 2. Start the server

```bash
# 方式一：使用 npm script
npm start

# 方式二：直接运行
node server.js
```

The server starts at `http://localhost:9000`, and the WebSocket connection URL is `ws://localhost:9000`.

### 3. Connect a client

#### Option 1: Node.js command-line client

```bash
# 使用默认设置连接
npm run client

# 或者直接运行
node client.js

# 指定服务器地址和客户端ID
node client.js ws://localhost:9000 my-client-id
```

#### Option 2: Browser client

Open the `client-browser.html` file directly in your browser, or access it through an HTTP server.

## Deploy to an HTTP function

Write a `scf_bootstrap` file with the following content:

```bash
#!/bin/bash
node server.js
```

Then upload it to the cloud function, and the deployment succeeds. (When you deploy the HTTP function, the WebSocket protocol option must be checked, that is, set to true)

After deploying to an HTTP function, access it with `wss://`.

## 💡 Features

### Server features
- ✅ WebSocket connection management
- ✅ Client identification
- ✅ Message broadcasting
- ✅ Heartbeat detection
- ✅ Connection status monitoring
- ✅ Graceful shutdown
- ✅ Error handling

### Client features
- ✅ Automatic reconnection
- ✅ Heartbeat keep-alive
- ✅ Command-line interaction (Node.js client)
- ✅ Graphical interface (browser client)
- ✅ Real-time chat
- ✅ Connection status display

## 🎮 Usage

### Node.js client commands

After you connect, you can use the following commands:

- `/help` - Show help information
- `/ping` - Send a heartbeat test
- `/status` - Show the connection status
- `/quit` or `/exit` - Exit the client
- Type text directly - Send a chat message
- `Ctrl+C` - Force quit

### Using the browser client

1. Enter the WebSocket server address (default: `ws://localhost:9000`)
2. Optional: enter a custom client ID
3. Click the "连接" ("Connect") button
4. Type your content in the message input box and send it
5. Use the control buttons to run a heartbeat test, clear messages and so on

## 📡 Message protocol

### Client message format

```json
{
  "type": "chat|ping",
  "content": "消息内容",
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Server response message format

```json
{
  "type": "welcome|chat|user_joined|user_left|pong|error",
  "clientId": "客户端ID",
  "message": "消息内容",
  "onlineCount": 5,
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Message types

| Type | Direction | Description |
|------|------|------|
| `chat` | Both directions | Chat message |
| `ping` | Client→Server | Heartbeat request |
| `pong` | Server→Client | Heartbeat response |
| `welcome` | Server→Client | Welcome message |
| `user_joined` | Server→Client | User joined notification |
| `user_left` | Server→Client | User left notification |
| `error` | Server→Client | Error message |

## ⚙️ Configuration options

### Environment variables

- `PORT` - Port the server listens on (default: 9000)

### Server configuration

You can change the following settings in `server.js`:

```javascript
const PORT = process.env.PORT || 9000;  // 监听端口
const heartbeatInterval = 30000;        // 心跳间隔（毫秒）
const maxReconnectAttempts = 5;         // 最大重连次数
```

### Client configuration

You can change the following settings in `client.js`:

```javascript
const maxReconnectAttempts = 5;         // 最大重连次数
const reconnectInterval = 3000;         // 重连间隔（毫秒）
const heartbeatInterval = 30000;        // 心跳间隔（毫秒）
```

## 🔧 Development and debugging

### Start development mode

```bash
# 启动服务端（开发模式）
npm run dev

# 在另一个终端启动客户端
npm run client
```

### Test multiple clients

You can start several clients at the same time to test multi-user chat:

```bash
# 终端1
node client.js ws://localhost:9000 alice

# 终端2  
node client.js ws://localhost:9000 bob

# 终端3
node client.js ws://localhost:9000 charlie
```

### Log output

The server prints detailed connection and message logs:

```
WebSocket 服务器运行在端口 9000
WebSocket 连接地址: ws://localhost:9000
新客户端连接: alice
收到来自 alice 的消息: { type: 'chat', content: 'Hello!' }
客户端 bob 断开连接
```
