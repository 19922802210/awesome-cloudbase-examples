[中文](./README.md) | English

# Cloudbase Agent (TypeScript)

A CloudBase agent service based on Express + the AG-UI protocol. It supports chat, conversation management, speech conversion, recommended questions and other features, and supports dual-prefix route mounting.

## Architecture overview

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           Express Server (:9000)                        │
│                                                                          │
│  AG-UI 标准路由 (createExpressRoutes 自动注册)                           │
│  ┌─────────────────┐  ┌──────────────────┐  ┌─────────────────────────┐  │
│  │ /send-message   │  │ /chat/completions│  │ /agui                   │  │
│  │ (AG-UI 协议)    │  │ (OpenAI 兼容)    │  │ (AG-UI 原生)            │  │
│  └────────┬────────┘  └────────┬─────────┘  └────────┬────────────────┘  │
│           └────────────────────┼──────────────────────┘                   │
│                                ▼                                          │
│                    DetectCloudbaseUserMiddleware                          │
│                          (JWT 认证)                                      │
│                                │                                          │
│  业务路由 (双前缀: / & /v1/aibot/bots/:botId)                           │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │  GET  /                    Bot 信息                              │    │
│  │  GET  /healthz             健康检查                              │    │
│  │  POST /wx-send-message     微信消息接口                          │    │
│  │  GET  /records             查询历史聊天记录                      │    │
│  │  POST /recommend-questions 获取推荐问题(SSE)                     │    │
│  │  POST /speech-to-text      语音转文字(ASR)                       │    │
│  │  POST /text-to-speech      文字转语音(TTS)                       │    │
│  │  GET  /text-to-speech      查询TTS结果                           │    │
│  │  POST /conversation        创建会话                              │    │
│  │  GET  /conversation        查询会话列表                          │    │
│  │  PATCH/DELETE /conversation/:conversation  更新/删除会话          │    │
│  │  POST/GET /feedback        用户反馈(stub)                        │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└──────────────┬───────────────────────┬──────────────────────────────────┘
               │                       │
               ▼                       ▼
┌────────────────────────┐  ┌─────────────────────────┐
│   CloudbaseAgent       │  │    WeChatAgent           │
│ (extends AbstractAgent)│◄─┤ (wraps CloudbaseAgent)   │
└───────────┬────────────┘  └─────────────────────────┘
            │
            ▼
┌──────────────────────────────────────────────────────────────┐
│                     Business Services                         │
│  ┌──────────────┐  ┌─────────────────┐  ┌──────────────┐    │
│  │ MainChat     │  │ ChatHistory     │  │ ChatTool     │    │
│  │ Service      │  │ Service         │  │ Service      │    │
│  └──────┬───────┘  └─────────────────┘  └──────────────┘    │
│         │                                                    │
│  ┌──────┴───────────┐  ┌───────────────────────────┐        │
│  │ ChatContext      │  │ ConversationRelation      │        │
│  │ Service          │  │ Service                   │        │
│  └──────────────────┘  └───────────────────────────┘        │
│                                                              │
│  ┌───────────────────────────┐                               │
│  │ RecommendQuestionsService │                               │
│  └───────────────────────────┘                               │
│                │                                             │
│                ▼                                             │
│  ┌───────────────────────────────────────────────────────┐  │
│  │              LLMCommunicator                           │  │
│  │  OpenAI SDK + @cloudbase/agent-adapter-llm 流处理     │  │
│  │  (convertMessagesToOpenAI + processOpenAIStream)       │  │
│  │                                                       │  │
│  │  streamEvents() → AG-UI 事件零翻译透传                │  │
│  │  stream()       → IMsgResult SSE 翻译输出             │  │
│  └───────────────────────┬───────────────────────────────┘  │
│                          │                                   │
│                          ▼                                   │
│                   ┌──────────────┐                           │
│                   │  McpClient   │                           │
│                   └──────────────┘                           │
└──────────────────────────────────────────────────────────────┘
```

## Directory structure

```
cloudbase-ts/
├── src/
│   ├── index.ts                           # Express 应用入口，路由注册
│   ├── agent.ts                           # CloudbaseAgent (AG-UI AbstractAgent)
│   ├── adapters/
│   │   └── context-adapter.ts             # Express Request → CloudbaseContext 转换
│   ├── middlewares/
│   │   └── detect-user.ts                 # JWT 用户认证中间件
│   ├── services/
│   │   ├── chat_main.service.ts           # 主对话服务（SSE 直出 chat() + AG-UI 透传 chatStream()）
│   │   ├── chat_history.service.ts        # 历史记录 CRUD（云开发数据模型 API）
│   │   ├── chat_context.service.ts        # 对话上下文组装（系统提示词、历史、工具结果）
│   │   ├── chat_tool.service.ts           # 工具调用（联网搜索、知识库、数据模型、文件、语音）
│   │   ├── conversation_relation.service.ts # 会话关系 CRUD
│   │   └── recommend_questions.service.ts # 推荐问题生成（SSE 流式）
│   ├── llm/
│   │   ├── llm_communicator.ts            # LLM 通信器（streamEvents 透传 + stream SSE + text 非流式）
│   │   └── mcp.ts                         # MCP 客户端（SSE/Streamable/Post 三种传输）
│   ├── config/
│   │   ├── env.ts                         # 环境变量读取（envId 优先级、apiKey 等）
│   │   ├── bot_config.ts                  # bot-config.yaml 解析（单例模式）
│   │   └── bot_info.ts                    # BotInfo 类定义
│   ├── types/
│   │   ├── context.ts                     # CloudbaseContext / RequestContext / ChatHistoryItem / SSESender
│   │   ├── entities.ts                    # ChatHistoryEntity / ConversationRelationEntity / 语音类型
│   │   └── bot_context.ts                 # BotContext 基类
│   └── utils/
│       ├── constants.ts                   # 常量（数据源名称、角色、触发源等）
│       ├── helpers.ts                     # 工具函数（randomId、safeJsonParse 等）
│       └── tcb.ts                         # 云开发工具（文件信息获取、MCP 图片处理、envId/README 替换）
├── bot-config.yaml                        # Bot 配置文件
├── Dockerfile                             # 多阶段构建（node:20-alpine）
├── scf_bootstrap                          # 云函数启动脚本
├── package.json                           # 依赖管理（ESM 模块）
├── tsconfig.json                          # TypeScript 编译配置
├── .env.example                           # 环境变量模板
└── README.md                              # 本文档
```

## Quick start

### 1. Install dependencies

```bash
npm install
# 或
pnpm install
```

Runtime dependencies:

| Dependency                     | Purpose                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| `@ag-ui/client`                | AG-UI protocol type definitions (AbstractAgent, EventType, etc.)                                              |
| `@cloudbase/agent-server`      | Automatic registration of AG-UI Express routes (createExpressRoutes)                                          |
| `@cloudbase/agent-adapter-llm` | LLM message conversion (convertMessagesToOpenAI) and stream processing (processOpenAIStream)                  |
| `@cloudbase/agent-adapter-wx`  | WeChat message adapter (WeChatAgent, createWxMessageHandler)                                                  |
| `@cloudbase/aiagent-framework` | AI tool-calling framework (web search, knowledge base retrieval, data model queries, speech conversion, etc.) |
| `@cloudbase/mcp`               | MCP PostClientTransport                                                                                       |
| `@cloudbase/node-sdk`          | CloudBase Node SDK (file upload/download/temporary URLs)                                                      |
| `@modelcontextprotocol/sdk`    | Standard MCP SDK (SSE/Streamable transports)                                                                  |
| `@dotenvx/dotenvx`             | Environment variable loading                                                                                  |
| `express`                      | HTTP server framework (v5)                                                                                    |
| `openai`                       | OpenAI SDK v6 (LLM calls)                                                                                     |
| `jwt-decode`                   | JWT decoding (user authentication)                                                                            |
| `js-yaml`                      | YAML configuration file parsing                                                                               |
| `nanoid`                       | Random ID generation                                                                                          |
| `rxjs`                         | Reactive programming library (version pinned to 7.8.1 via overrides)                                          |

### 2. Configure environment variables

Copy the environment variable template:

```bash
cp .env.example .env
```

Edit the `.env` file in the project root directory:

```env
# 云开发环境 ID（本地开发必需）
CLOUDBASE_ENV_ID=your-env-id

# 云开发 API Key（用于调用云开发 OpenAPI）
CLOUDBASE_APIKEY=your-api-key
```

> **Note**: The `.env` file is in the project root directory (at the same level as `package.json`), and the code loads it via `path.join(process.cwd(), '.env')`.

### 3. Configure the Bot

Edit the `bot-config.yaml` file in the project root directory. Main configuration options:

| Option                    | Description                                                                    | Default                                                |
| ------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------ |
| `name`                    | Bot name                                                                       | 云开发 Agent ("CloudBase Agent")                       |
| `model`                   | Model identifier                                                               | deepseek-v4.1-flash-1214                               |
| `baseURL`                 | LLM request URL (supports the `{{envId}}` template variable)                   | -                                                      |
| `agentSetting`            | Persona and reply constraints (supports the `{{README.md}}` template variable) | -                                                      |
| `introduction`            | Description                                                                    | -                                                      |
| `welcomeMessage`          | Welcome message                                                                | -                                                      |
| `initQuestions`           | Initial question list                                                          | []                                                     |
| `isNeedRecommend`         | Whether to enable recommended questions                                        | false                                                  |
| `knowledgeBase`           | Knowledge base ID list                                                         | []                                                     |
| `databaseModel`           | Data model table list                                                          | []                                                     |
| `searchNetworkEnable`     | Web search switch                                                              | false                                                  |
| `searchFileEnable`        | File chat switch                                                               | false                                                  |
| `mcpServerList`           | MCP service list (each item contains name/url/transport/tools)                 | []                                                     |
| `voiceSettings`           | Voice input/output settings (including enable/inputType/outputType)            | enable: false, inputType: "16k_zh", outputType: 501007 |
| `multiConversationEnable` | Multi-conversation mode                                                        | false                                                  |

### 4. Start the development server

```bash
# 开发模式（热重载）
npm run dev

# 编译后运行
npm run build
npm start
```

Output after a successful start:

```
Cloudbase Agent server is running on port 9000
Environment: your-env-id
Bot Name: 云开发 Agent
```

### 5. Test the endpoints

```bash
# 健康检查
curl http://localhost:9000/healthz

# Bot 信息
curl http://localhost:9000/v1/aibot/bots/my-bot

# AG-UI 对话（SSE 流式响应）
curl -X POST http://localhost:9000/send-message \
  -H "Content-Type: application/json" \
  -d '{
    "messages": [{"id":"msg-1","role":"user","content":"你好"}],
    "threadId": "test-thread",
    "runId": "test-run"
  }'
```

## API endpoints

All business routes support dual prefixes: `/` and `/v1/aibot/bots/:botId`.

### AG-UI standard endpoints (registered automatically by createExpressRoutes)

| Route               | Method | Description                                  |
| ------------------- | ------ | -------------------------------------------- |
| `/send-message`     | POST   | AG-UI chat endpoint (SSE streaming response) |
| `/chat/completions` | POST   | OpenAI-compatible endpoint                   |
| `/agui`             | POST   | Native AG-UI endpoint                        |

### Business routes

| Route                         | Method   | Description                                                            |
| ----------------------------- | -------- | ---------------------------------------------------------------------- |
| `/`                           | GET      | Get Bot info (name, model, configuration, etc.)                        |
| `/healthz`                    | GET      | Health check                                                           |
| `/wx-send-message`            | POST     | WeChat message handling (WeChatAgent)                                  |
| `/records`                    | GET      | Query chat history (query: sort, pageSize, pageNumber, conversationId) |
| `/recommend-questions`        | POST     | Get recommended questions (SSE streaming response, body: msg, history) |
| `/conversation`               | POST     | Create a conversation (body: userId, title)                            |
| `/conversation`               | GET      | Query the conversation list (query: limit, offset, userId)             |
| `/conversation/:conversation` | PATCH    | Update a conversation title (body: title)                              |
| `/conversation/:conversation` | DELETE   | Delete a conversation                                                  |
| `/speech-to-text`             | POST     | Speech-to-text ASR (body: url, voiceFormat, engSerViceType)            |
| `/text-to-speech`             | POST     | Text-to-speech TTS (body: text, voiceType)                             |
| `/text-to-speech`             | GET      | Query the TTS result (query: taskId)                                   |
| `/feedback`                   | POST/GET | User feedback (stub, returns a NotImplemented error)                   |

## Environment variables

| Variable name      | Local development | CloudBase Run             | Description                                     |
| ------------------ | ----------------- | ------------------------- | ----------------------------------------------- |
| `CLOUDBASE_ENV_ID` | ✅ Required       | ❌ Injected automatically | CloudBase environment ID                        |
| `CLOUDBASE_APIKEY` | ✅ Required       | ✅ Must be configured     | CloudBase API Key                               |
| `CBR_ENV_ID`       | -                 | Injected automatically    | CloudBase Run environment ID (highest priority) |
| `SCF_NAMESPACE`    | -                 | Injected automatically    | Cloud function environment ID                   |

> **Environment ID lookup priority**: `CBR_ENV_ID` > `SCF_NAMESPACE` > `CLOUDBASE_ENV_ID`
>
> **Service port**: Fixed at 9000

## AG-UI protocol

### Request format

```typescript
interface SendMessageRequest {
  messages: Array<{
    id: string;
    role: "user" | "assistant" | "system";
    content: string;
  }>;
  threadId?: string;
  runId?: string;
  state?: Record<string, unknown>;
  forwardedProps?: {
    /** 用户消息，覆盖从 messages 中提取的最后一条消息 */
    msg?: string;
    /** 文件列表 */
    files?: string[];
    /** 是否启用联网搜索 */
    searchEnable?: boolean;
    /** 是否使用 SSE 模式 */
    needSSE?: boolean;
    /** 聊天历史，覆盖从 messages 中提取的历史 */
    history?: Array<{ role: string; content: string }>;
  };
}
```

### AG-UI response events

Over the AG-UI channel, CloudbaseAgent passes through all events produced by `processOpenAIStream` with zero translation. Typical event sequences:

**Regular chat:**

```
RUN_STARTED → TEXT_MESSAGE_START → TEXT_MESSAGE_CONTENT* → TEXT_MESSAGE_END → RUN_FINISHED
```

**Deep-thinking models (such as DeepSeek-R1):**

```
RUN_STARTED → THINKING_START → THINKING_TEXT_MESSAGE_START → THINKING_TEXT_MESSAGE_CONTENT* → THINKING_TEXT_MESSAGE_END → THINKING_END → TEXT_MESSAGE_START → TEXT_MESSAGE_CONTENT* → TEXT_MESSAGE_END → RUN_FINISHED
```

**Tool calls:**

```
RUN_STARTED → TOOL_CALL_START → TOOL_CALL_ARGS* → TOOL_CALL_END → TEXT_MESSAGE_START → TEXT_MESSAGE_CONTENT* → TEXT_MESSAGE_END → RUN_FINISHED
```

```typescript
// 运行生命周期
{ type: "RUN_STARTED", runId: string, threadId: string }
{ type: "RUN_FINISHED" }
{ type: "RUN_ERROR", message: string }                                         // 错误时

// 文本消息
{ type: "TEXT_MESSAGE_START", messageId: string, role: "assistant" }
{ type: "TEXT_MESSAGE_CONTENT", messageId: string, delta: string }             // 增量文本
{ type: "TEXT_MESSAGE_END", messageId: string }

// 深度思考（Thinking）
{ type: "THINKING_START" }
{ type: "THINKING_TEXT_MESSAGE_START", messageId: string }
{ type: "THINKING_TEXT_MESSAGE_CONTENT", messageId: string, delta: string }    // 推理增量文本
{ type: "THINKING_TEXT_MESSAGE_END", messageId: string }
{ type: "THINKING_END" }

// 工具调用
{ type: "TOOL_CALL_START", toolCallId: string, toolCallName: string }
{ type: "TOOL_CALL_ARGS", toolCallId: string, delta: string }                 // 工具参数增量
{ type: "TOOL_CALL_END", toolCallId: string }
```

> **Architecture note**: The AG-UI channel (`CloudbaseAgent.runAsync()`) passes through all events produced by `processOpenAIStream` **with zero translation**, and all event types (including the `THINKING_*` series and the `TOOL_CALL_*` series) are delivered to the frontend in full. The direct SSE output channel (`LLMCommunicator.stream()`), on the other hand, translates AG-UI events into the `IMsgResult` format (`type: "text"`, `"reasoning"`, `"thinking_start"`, etc.) for output.

## Core modules

### CloudbaseAgent (`agent.ts`)

Extends `AbstractAgent` from `@ag-ui/client` and implements the `run()` method, which returns `Observable<BaseEvent>`. Internal flow:

1. Refresh the request context (userId, etc.) from `input.state` to make sure it is consistent with the information injected by the middleware
2. Send `RUN_STARTED`
3. Extract the overridable fields (`msg`, `files`, `searchEnable`, `needSSE`, `history`) from `forwardedProps`, falling back to extracting them from `messages`
4. Assemble the message context (system prompt + history + tool results + user message) via `ChatContextService.prepareMessages()`
5. Create the chat record via `MainChatService.beforeStream()`
6. Call `LLMCommunicator.streamEvents()` to get the AG-UI event stream, and pass all events through to the subscriber **with zero translation**
7. Intercept only `TEXT_MESSAGE_CONTENT`, to accumulate `fullContent` (for saving to the database), and `RUN_ERROR`, to terminate the stream
8. Save the reply content via `MainChatService.afterStream()`
9. Send `RUN_FINISHED`

### LLMCommunicator (`llm/llm_communicator.ts`)

The LLM communicator, which provides three calling methods:

- **`streamEvents()`**: The AG-UI event pass-through channel (`AsyncGenerator<BaseEvent>`), which directly yields all raw AG-UI events produced by `processOpenAIStream` without any translation or filtering. All event types (including `THINKING_*`, `TOOL_CALL_*`, `TEXT_MESSAGE_*`, etc.) are passed through in full. On error, it produces a `RUN_ERROR` event.
- **`stream()`**: The direct SSE output channel, which translates AG-UI events into the `IMsgResult` format (`type: "text"`, `"reasoning"`, `"thinking_start"`, `"thinking_text_start"`, `"thinking_text_end"`, `"thinking_end"`, `"tool_call_start"`, `"tool_call_args"`, `"tool_call_end"`, `"finish"`, `"error"`) and outputs them via SSESender in the `data: {...}\n\n` format
- **`text()`**: A non-streaming call that returns the complete response via a callback function

All three methods use `convertMessagesToOpenAI` from `@cloudbase/agent-adapter-llm` to convert the message format, and the streaming methods use `processOpenAIStream` to process the OpenAI stream.

### McpClient (`llm/mcp.ts`)

Supports three MCP transport protocols:

- **SSE** (`SSEClientTransport`) - via `@modelcontextprotocol/sdk`
- **Streamable HTTP** (`StreamableHTTPClientTransport`) - via `@modelcontextprotocol/sdk`
- **Post** (`PostClientTransport`) - via `@cloudbase/mcp`

MCP URLs are restricted to the `*.service.tcloudbase.com` or `*.api.tcloudbasegateway.com` domains. Base64 images in tool results are automatically uploaded to cloud storage and replaced with temporary URLs.

### ChatContextService (`services/chat_context.service.ts`)

Assembles the complete message list sent to the LLM:

1. Tidy up the history records (make sure user/assistant messages appear in pairs and content is not empty, limited to 20 entries)
2. If no history is passed in, query the latest 10 records from the database (per `HISTORY_PAGE_SIZE`) and take the chats from the last 24 hours
3. Call the tool service to get background knowledge (knowledge base retrieval, web search, file search, data model queries)
4. Generate the system message, which includes the role setting and prompt injection protection
5. Data model queries have the highest priority: if `databaseModel` is configured, the data model results are used first; otherwise the knowledge base, web search and file search run concurrently

### Data storage

Uses `fetch` to operate on two data tables via the CloudBase data model OpenAPI (`https://{envId}.api.tcloudbasegateway.com/v1/model/prod/{datasource}/create|update|list|delete`):

- `ai_bot_chat_history_5hobd2b` — chat history records
- `conversation_relation_5hobd2b` — conversation relations

> **Note**: Data operations call the OpenAPI directly with `fetch` instead of `@cloudbase/node-sdk`. `@cloudbase/node-sdk` is only used for file upload/download/temporary URL operations.

## Deployment

### CloudBase Run deployment

The project already includes a Dockerfile (multi-stage build):

```dockerfile
# 构建阶段
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm i
COPY tsconfig*.json ./
COPY src ./src
RUN npm run build

# 运行阶段
FROM node:20-alpine AS runner
WORKDIR /app
COPY package*.json ./
RUN npm i --production
COPY --from=builder /app/dist ./dist
COPY bot-config.yaml ./
COPY README.md ./
ENV NODE_ENV=production
EXPOSE 9000
CMD ["node", "dist/index.js"]
```

Deployment steps:

```bash
tcb cloudrunfunction deploy
```

### CloudBase Run environment variable configuration

Configure in the CloudBase Run console:

- `CLOUDBASE_APIKEY` — CloudBase API Key

Injected automatically in the CloudBase Run environment:

- `CBR_ENV_ID` — environment ID (highest priority)

### Cloud function deployment

The project includes the `scf_bootstrap` startup script:

```sh
#!/bin/sh
node dist/index.js
```

## Notes

1. **ESM modules**: The project uses ESM (`"type": "module"`); all imports must include the `.js` extension
2. **rxjs version pinning**: `rxjs: "7.8.1"` is pinned via package.json `overrides` to avoid type conflicts with `@ag-ui/client`
3. **Bot configuration template variables**: `baseURL` in `bot-config.yaml` supports the `{{envId}}` template variable, and `agentSetting` supports the `{{README.md}}` template variable (automatically replaced with the contents of the README file)
4. **Node.js version**: Requires >= 18.0.0 (package.json engines setting)
5. **Fixed port**: The service port is fixed at 9000

## Troubleshooting

### TypeScript compilation errors

If you run into rxjs type conflicts:

1. Make sure `overrides` in `package.json` is configured with `rxjs: "7.8.1"`
2. Make sure `skipLibCheck: true` is enabled in `tsconfig.json`

### Environment variables not loaded

1. Confirm that the `.env` file is in the project root directory (at the same level as `package.json`)
2. The environment variable name is correct: `CLOUDBASE_ENV_ID` (not `TCB_ENV_ID`)
3. In CloudBase Run/cloud function environments, `CBR_ENV_ID` or `SCF_NAMESPACE` is injected automatically

### Bot configuration not loaded

1. Does `bot-config.yaml` exist in the project root directory?
2. Is the YAML format correct (you can validate it with `js-yaml`)?

## Endpoint usage examples

### Create a conversation

```bash
curl -X POST http://localhost:9000/conversation \
  -H "Content-Type: application/json" \
  -d '{"userId": "user-123", "title": "新对话"}'
# {"conversationId":"abc123..."}
```

### Query the conversation list

```bash
curl "http://localhost:9000/conversation?limit=10&offset=0&userId=user-123"
# {"conversationList":[...],"total":5}
```

### Update a conversation title

```bash
curl -X PATCH http://localhost:9000/conversation/conv-123 \
  -H "Content-Type: application/json" \
  -d '{"title": "新标题"}'
# {"success":true}
```

### Delete a conversation

```bash
curl -X DELETE http://localhost:9000/conversation/conv-123
# {"success":true}
```

### Query chat records

```bash
curl "http://localhost:9000/records?conversationId=conv-123&pageSize=20&pageNumber=1&sort=desc"
# {"recordList":[...],"total":100}
```

### Speech-to-text

```bash
curl -X POST http://localhost:9000/speech-to-text \
  -H "Content-Type: application/json" \
  -d '{"url": "https://example.com/audio.mp3", "voiceFormat": "mp3", "engSerViceType": "16k_zh"}'
# {"result":"识别出的文字内容..."}
```

### Text-to-speech

```bash
curl -X POST http://localhost:9000/text-to-speech \
  -H "Content-Type: application/json" \
  -d '{"text": "要转换为语音的文字", "voiceType": "101001"}'
# {"taskId":"task-xxx"}
```

### Get recommended questions (SSE)

```bash
curl -X POST http://localhost:9000/recommend-questions \
  -H "Content-Type: application/json" \
  -d '{"msg": "用户最新消息", "history": [{"role": "user", "content": "之前的问题"}, {"role": "assistant", "content": "之前的回答"}]}'
# SSE 流式响应
```
