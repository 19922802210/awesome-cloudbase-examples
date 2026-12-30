中文 | [English](./README.en.md)

# Agent UI 小程序示例

基于云开发 AI 能力的智能对话组件 `agent-ui` 的小程序示例。组件既可以对接云开发 Agent（智能体），也可以直接调用云开发大模型，组件源码位于 `miniprogram/components/agent-ui`，可直接拷贝到已有小程序中使用。组件的独立仓库为 [TencentCloudBase/cloudbase-agent-ui](https://github.com/TencentCloudBase/cloudbase-agent-ui)。

## 功能

- 两种对话模式：`chatMode: "bot"` 对接 Agent，`chatMode: "model"` 直接调用大模型
- 流式输出，支持展示模型的思考过程
- Agent 模式下支持联网搜索开关、上传文件、下拉加载历史记录、推荐问题和回答反馈
- 回答内容按 Markdown 渲染

## 目录结构

```
tcb-agent-ui
├── miniprogram
│   ├── app.js                    # 初始化云开发环境，在这里填写环境 ID
│   ├── components/agent-ui       # agent-ui 组件源码
│   └── pages
│       ├── index                 # 组件说明页
│       └── chatBot               # 对话页，在这里配置组件参数
├── project.config.json
└── project.private.config.json   # 开发者工具本地配置（调试基础库版本等）
```

## 环境要求

- 微信开发者工具，调试基础库 **3.15.1 及以上**。`chatMode: "model"` 通过 `wx.cloud.extend.AI.createModel("cloudbase")` 调用大模型，低于 3.15.1 的基础库不支持，见[小程序调用](https://docs.cloudbase.net/ai/model/miniprogram-access)。本项目的 `project.private.config.json` 已将调试基础库设为 3.15.1。
- 已开通云开发环境。
- 对接大模型：在云开发控制台「AI → 生文模型」中启用要调用的模型。
- 对接 Agent：在云开发平台「AI」中创建 Agent，记下 Agent ID（即 `botId`）。

## 快速开始

1. 使用微信开发者工具导入本目录，填入自己的小程序 AppID。
2. 在 `miniprogram/app.js` 中填写云开发环境 ID：

   ```js
   wx.cloud.init({
     env: "你的环境ID",
     traceUser: true,
   });
   ```

3. 在 `miniprogram/pages/chatBot/chatBot.js` 的 `data` 中配置组件参数，二选一：

   对接大模型（默认配置）：

   ```js
   chatMode: "model",
   modelConfig: {
     modelProvider: "cloudbase", // 固定为 cloudbase
     quickResponseModel: "hy4-flash", // 模型 ID
     logo: "",
     welcomeMsg: "欢迎语",
   },
   ```

   对接 Agent：

   ```js
   chatMode: "bot",
   agentConfig: {
     botId: "你的 Agent ID",
     allowWebSearch: true,
     allowUploadFile: true,
     allowPullRefresh: true,
   },
   ```

4. 编译运行，在首页展开对应的配置说明，点击「我已配置，去体验」进入对话页。

## 组件参数

| 参数 | 类型 | 说明 |
| --- | --- | --- |
| `chatMode` | string | `"bot"` 对接 Agent，`"model"` 对接大模型 |
| `showBotAvatar` | boolean | 是否在对话框左侧显示头像 |
| `agentConfig.botId` | string | Agent ID，`chatMode` 为 `"bot"` 时必填 |
| `agentConfig.allowWebSearch` | boolean | 是否展示联网搜索开关（Agent 本身需开启联网搜索），默认 `true` |
| `agentConfig.allowUploadFile` | boolean | 是否展示文件上传，默认 `true` |
| `agentConfig.allowPullRefresh` | boolean | 是否允许下拉加载历史记录，默认 `true` |
| `modelConfig.modelProvider` | string | `chatMode` 为 `"model"` 时必填，填 `"cloudbase"` |
| `modelConfig.quickResponseModel` | string | `chatMode` 为 `"model"` 时必填，模型 ID，如 `hy4-flash`、`hy4`、`deepseek-v4.1-flash-1214` |
| `modelConfig.logo` | string | 页面 logo，选填 |
| `modelConfig.welcomeMsg` | string | 欢迎语，选填 |

平台会不定期上线新模型、下线旧模型，可用的模型 ID 以[可用模型列表](https://docs.cloudbase.net/ai/available-models)和云开发控制台为准，下线计划见[已下线模型列表](https://docs.cloudbase.net/ai/deprecated-models)。

## 文件上传说明

- 单个文件不超过 10M，单次最多上传 5 个文件
- 支持 pdf、txt、doc、docx、ppt、pptx、xls、xlsx、csv
- 需要在[微信公众平台](https://mp.weixin.qq.com)把 `https://{你的环境ID}.api.tcloudbasegateway.com` 加入 request 合法域名

## 集成到已有小程序

1. 拷贝 `miniprogram/components/agent-ui` 目录到你的小程序。
2. 在页面的 `.json` 文件中注册组件：

   ```json
   {
     "usingComponents": {
       "agent-ui": "/components/agent-ui/index"
     }
   }
   ```

3. 在页面的 `.wxml` 文件中使用组件：

   ```html
   <agent-ui agentConfig="{{agentConfig}}" showBotAvatar="{{showBotAvatar}}" chatMode="{{chatMode}}" modelConfig="{{modelConfig}}"></agent-ui>
   ```

4. 在页面的 `.js` 文件的 `data` 中写入[快速开始](#快速开始)第 3 步的配置。

## 参考文档

- [小程序调用大模型](https://docs.cloudbase.net/ai/model/miniprogram-access)
- [微信小程序基础库 API（wx.cloud.extend.AI）](https://docs.cloudbase.net/ai/sdk-reference/wxExtendAi)
- [可用模型列表](https://docs.cloudbase.net/ai/available-models)
- [已下线模型列表](https://docs.cloudbase.net/ai/deprecated-models)
