[中文](./README.md) | English

# Agent project based on CloudBase Run

This example project is a sample CloudBase Agent project and includes the cloud function part. It is an example project for the [CloudBase Agent](https://docs.cloudbase.net/ai/cbrf-agent/intro) documentation.

This example project mainly demonstrates how to develop and debug a CloudBase Agent in a local development environment, and how to implement basic chat, web search, knowledge base queries, file queries and other features in an Agent.

## Directory overview

```sh
$ tree -L 3
.
├── Dockerfile                ## 编译镜像
├── README.md
├── bot-config.yaml           ## agent 配置
├── cloudbase-functions.json  ## 项目路由配置
├── package-lock.json
├── package.json
├── src
│   ├── bot.ts
│   ├── bot_config.ts
│   ├── bot_context.ts
│   ├── bot_info.ts
│   ├── chat_context.service.ts
│   ├── chat_history.service.ts
│   ├── chat_main.service.ts
│   ├── chat_recommend_questions.service.ts
│   ├── chat_tool.service.ts
│   ├── chat_wx.service.ts
│   ├── config.ts
│   ├── constant.ts
│   ├── conversation_relation.service.ts
│   ├── index.ts              ## 函数入口
│   ├── llm.ts
│   ├── mcp.ts
│   ├── tcb.ts
│   ├── utils.ts
│   └── wx_api.service.ts
└── tsconfig.json

2 directories, 25 files
```

## Agent project dependency overview

Dependency overview

![Dependency overview](https://qcloudimg.tencent-cloud.cn/raw/e915a09177240bd39cf23c09c0a96ce5.png)

### bot-config.yaml configuration

Set up the `agent` capabilities in the `bot-config.yaml` file. For the `baseURL` field, you can refer to the following:

```sh
# 云开发内置模型统一使用 cloudbase 分组，model 填模型 ID（如 deepseek-v4.1-flash-1214、hy4-flash）
# CloudBase built-in models all use the cloudbase group; set `model` to a model ID (e.g. deepseek-v4.1-flash-1214, hy4-flash)
baseURL: https://{{envId}}.api.tcloudbasegateway.com/v1/ai/cloudbase
```

For available models, see the [list of available models](https://docs.cloudbase.net/ai/available-models); for retired models, see the [list of retired models](https://docs.cloudbase.net/ai/deprecated-models).
See [available models](https://docs.cloudbase.net/ai/available-models) and [retired models](https://docs.cloudbase.net/ai/deprecated-models).

## Start the project

### Start the cloud function part

Go to the `agent` function directory and install the dependencies:

```sh
npm i
```

Compile the TypeScript code:

```sh
npx tsc -w
```

Start the Agent service:

```sh
tcb cloudrun run -w --dotEnvFilePath=.env --enableCors=true --runMode agent -e {your-envId} --agentId {your-botId}
```

Parameters:

- `your-envId`: CloudBase environment ID, which you can find in the CloudBase console
- `your-botId`: Agent ID, which you can find in the CloudBase console

After the service starts, the frontend debugging page opens automatically: <http://127.0.0.1:3000/cloudrun-run-ui/index.html>. You can debug directly in the browser.

### curl call examples

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"你好","searchEnable":false,"files":[]}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"最近天气怎么样？","searchEnable":true,"files":[]}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"最近天气怎么样？","searchEnable":true,"files":["cloud://xxxx.4321-xxxx-0000000000/path-to-file"]}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"概括下文件内容？","searchEnable":true,"files":["cloud://xxxx.4321-xxxx-0000000000/path-to-file"]}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"介绍一下云托管？","searchEnable":true,"files":["cloud://xxxx.4321-xxxx-0000000000/path-to-file"]}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"介绍一下云托管？","searchEnable":false}'
```

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
  -H 'Accept: text/event-stream' \
  -H 'Content-Type: application/json' \
  --data-raw '{"msg":"总结下最近 30 天的用户访问情况？","searchEnable":false}'
```

### Agent features

#### Chat record queries

Agent chat records are all stored in the `ai_bot_chat_history_5hobd2b` data model. You can query the chat history in ` 腾讯云CloudBase控制台 -> 数据库 -> 文档型 -> 数据模型` (Tencent CloudBase console -> Database -> Document-based -> Data model).

![Chat record storage](https://qcloudimg.tencent-cloud.cn/raw/d159b8053226969a65a2e7a4c99cb150.png)

#### Web queries

Configuration field

```yaml
searchNetworkEnable: true
```

Request

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
--header 'Accept: text/event-stream' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <token>' \
--data '{
    "msg": "今日天气",
    "searchEnable": true
}'
```

Response data

```json
{
    "type": "search",
    "created": 1750038921037,
    "model": "hunyuan",
    "role": "assistant",
    "content": "",
    "search_info": {
        "search_results": [
            {
                "index": 1,
                "title": "今日广东仍有强降雨 16日至18日中东部地区高温发展增多--社会·法治--人民网",
                "url": "http://society.people.com.cn/n1/2025/0616/c1008-40501353.html"
            },
            {
                "index": 2,
                "title": "大风+暴雨双预警!多地将有强对流天气,河南还要再热两天 - 今日头条",
                "url": "https://www.toutiao.com/article/7516354773910667776/"
            }
        ]
    },
    "finish_reason": "continue"
}
{
    "type": "text",
    "created": 1750045094055,
    "role": "assistant",
    "content": "相关回答",
    "finish_reason": "continue",
}
```

#### File chat

Configuration field

```yaml
searchFileEnable: true
```

How to get the file URL
![How to get the file ID](https://qcloudimg.tencent-cloud.cn/raw/24941b6c489b8a0a76c90f021241ca1d.png)

Request

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
--header 'Accept: text/event-stream' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <token>' \
--data '{
    "msg": "图片说了什么",
    "files":["cloud://url.xxx"]
}'
```

File-related response data

```sh
{
    "type": "'search_file',",
    "created": 1750043592705,
    "model": "hunyuan",
    "role": "assistant",
    "content": "这张图片展示了一个卡通形象。",
    "finish_reason": "continue"
}
{
    "type": "text",
    "created": 1750045094055,
    "role": "assistant",
    "content": "相关回答",
    "finish_reason": "continue",
}
```

#### Database queries

Configuration field

```yaml
databaseModel:
  - "lcap-data-4xxxx"
```

How to get the database ID configuration
![How to get the database ID configuration](https://qcloudimg.tencent-cloud.cn/raw/276ca69d15306ae43c41f762a1aebf01.png)

Request

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
--header 'Accept: text/event-stream' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <token>' \
--data '{
    "msg": "表中有的多少条数据"
}'
```

Response data

```json
{
    "type": "db",
    "created": 1750045094055,
    "role": "assistant",
    "content": "",
    "finish_reason": "continue",
    "search_results": {
        "relateTables": 1
    }
}
{
    "type": "text",
    "created": 1750045094055,
    "role": "assistant",
    "content": "相关回答",
    "finish_reason": "continue",
}
```

#### Knowledge base queries

Configuration field

```yaml
knowledgeBase:
  - "知识库ID"
```

How to get the knowledge base ID configuration
![How to get the knowledge base ID configuration](https://qcloudimg.tencent-cloud.cn/raw/d5076c193baa72b31f67f58d86df4bd3.png)

Request

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
--header 'Accept: text/event-stream' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <token>' \
--data '{
    "msg": "如何开发小程序"
}'
```

Response data

```sh
{
    "type": "knowledge",
    "created": 1750043592705,
    "role": "assistant",
    "content": "",
    "finish_reason": "continue",
    "knowledge_base": [],
    "knowledge_meta": []
}
{
    "type": "text",
    "created": 1750045094055,
    "role": "assistant",
    "content": "相关回答",
    "finish_reason": "continue",
}
```

#### MCP service calls

Configuration field

```yaml
mcpServerList:
  - tools:
      - name: hunyuanText2Image
    url: https://your-env-id.api.tcloudbasegateway.com/v1/cloudrun/your-service-name/messages
    name: your-service-name
```

When creating the MCP service, you need to add an environment variable:

```txt
SKIP_VERIFY_ACCESS: true
```

![Create an MCP service](https://qcloudimg.tencent-cloud.cn/raw/19acb3bec8a761b0aa9bcf5964613310.png)

How to get the service name configuration
![How to get the service name configuration](https://qcloudimg.tencent-cloud.cn/raw/13b660c6acf7ae583c13277933a2f5e9.png)

Request

```sh
curl 'http://127.0.0.1:3000/v1/aibot/bots/{your-botId}/send-message' \
--header 'Accept: text/event-stream' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <token>' \
--data '{
    "msg": "表中有的多少条数据"
}'
```

Response data

```json
{
    "type": "tool-call",
    "created": 1750055422647,
    "record_id": "record-xxx",
    "model": "hunyuan-lite",
    "content": "",
    "usage": {},
    "tool_call": {
        "index": 0,
        "id": "call_d17rjvk2c3m65plh0990",
        "type": "function",
        "function": {
            "name": "",
            "arguments": {}
        }
    }
}
{
    "type": "text",
    "created": 1750045094055,
    "role": "assistant",
    "content": "相关回答",
    "finish_reason": "continue",
}

```

#### Voice input and output

Configuration field

```yaml
voiceSettings:
  ## 是否开启
  enable: false
  ## 语音输入引擎模型类型
  inputType: "16k_zh"
  ## 语音输出音色
  outputType: 501007
```

For the enum values of the `inputType` field, refer to
the `EngSerViceType` field in [speech input engine model types](https://cloud.tencent.com/document/product/1093/35646#2.-.E8.BE.93.E5.85.A5.E5.8F.82.E6.95.B0)

For the enum values of the `outputType` field, refer to
[speech output voice types](https://cloud.tencent.com/document/product/1073/92668)


#### Multi-conversation mode

```yaml
multiConversationEnable: true  ## 开启多会话模式
```
