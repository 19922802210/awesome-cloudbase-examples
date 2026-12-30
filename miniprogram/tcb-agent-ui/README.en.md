[中文](./README.md) | English

# Agent UI Mini Program Example

A WeChat Mini Program example of `agent-ui`, a chat component built on CloudBase AI. The component can talk to a CloudBase Agent or call a CloudBase large language model directly. Its source code is in `miniprogram/components/agent-ui` and can be copied into an existing mini program. The standalone repository is [TencentCloudBase/cloudbase-agent-ui](https://github.com/TencentCloudBase/cloudbase-agent-ui).

## Features

- Two chat modes: `chatMode: "bot"` talks to an Agent, `chatMode: "model"` calls a model directly
- Streaming output, including the model's reasoning when the model returns it
- In Agent mode: web search switch, file upload, pull-down to load history, suggested questions and answer feedback
- Answers are rendered as Markdown

## Directory structure

```
tcb-agent-ui
├── miniprogram
│   ├── app.js                    # initializes CloudBase; put your environment ID here
│   ├── components/agent-ui       # agent-ui component source
│   └── pages
│       ├── index                 # component guide page
│       └── chatBot               # chat page; configure the component here
├── project.config.json
└── project.private.config.json   # local DevTools settings (debug base library version, etc.)
```

## Requirements

- WeChat DevTools with debug base library **3.15.1 or later**. `chatMode: "model"` calls the model through `wx.cloud.extend.AI.createModel("cloudbase")`, which base libraries below 3.15.1 do not support; see [Mini Program Integration](https://docs.cloudbase.net/en/ai/model/miniprogram-access). This project's `project.private.config.json` already sets the debug base library to 3.15.1.
- A CloudBase environment.
- Model mode: enable the model you want to call in the CloudBase console under "AI → Text models" (生文模型).
- Agent mode: create an Agent in the CloudBase platform under "AI" and note its Agent ID (the `botId`).

## Quick start

1. Import this directory in WeChat DevTools and fill in your own mini program AppID.
2. Set your CloudBase environment ID in `miniprogram/app.js`:

   ```js
   wx.cloud.init({
     env: "your-env-id",
     traceUser: true,
   });
   ```

3. Configure the component in `data` of `miniprogram/pages/chatBot/chatBot.js`, choosing one of the two modes:

   Model mode (the default configuration):

   ```js
   chatMode: "model",
   modelConfig: {
     modelProvider: "cloudbase", // always "cloudbase"
     quickResponseModel: "hy4-flash", // model ID
     logo: "",
     welcomeMsg: "欢迎语", // welcome message shown in the chat
   },
   ```

   Agent mode:

   ```js
   chatMode: "bot",
   agentConfig: {
     botId: "your-agent-id",
     allowWebSearch: true,
     allowUploadFile: true,
     allowPullRefresh: true,
   },
   ```

4. Compile and run. On the home page, expand the matching guide and tap "我已配置，去体验" (I have configured it, try it) to open the chat page.

## Component properties

| Property | Type | Description |
| --- | --- | --- |
| `chatMode` | string | `"bot"` for an Agent, `"model"` for a model |
| `showBotAvatar` | boolean | Whether to show the avatar on the left of each answer |
| `agentConfig.botId` | string | Agent ID; required when `chatMode` is `"bot"` |
| `agentConfig.allowWebSearch` | boolean | Whether to show the web search switch (the Agent itself must have web search enabled); default `true` |
| `agentConfig.allowUploadFile` | boolean | Whether to show file upload; default `true` |
| `agentConfig.allowPullRefresh` | boolean | Whether pull-down loads chat history; default `true` |
| `modelConfig.modelProvider` | string | Required when `chatMode` is `"model"`; set it to `"cloudbase"` |
| `modelConfig.quickResponseModel` | string | Required when `chatMode` is `"model"`; a model ID such as `hy4-flash`, `hy4` or `deepseek-v4.1-flash-1214` |
| `modelConfig.logo` | string | Page logo; optional |
| `modelConfig.welcomeMsg` | string | Welcome message; optional |

CloudBase adds new models and retires old ones from time to time. Check the [available models list](https://docs.cloudbase.net/en/ai/available-models) and the CloudBase console for current model IDs, and the [deprecated models list](https://docs.cloudbase.net/en/ai/deprecated-models) for retirement dates.

## File upload

- Up to 10 MB per file and up to 5 files per message
- Supported types: pdf, txt, doc, docx, ppt, pptx, xls, xlsx, csv
- Add `https://{your-env-id}.api.tcloudbasegateway.com` to the request domain allowlist in the [WeChat Official Accounts Platform](https://mp.weixin.qq.com)

## Add the component to an existing mini program

1. Copy the `miniprogram/components/agent-ui` directory into your mini program.
2. Register the component in the page's `.json` file:

   ```json
   {
     "usingComponents": {
       "agent-ui": "/components/agent-ui/index"
     }
   }
   ```

3. Use the component in the page's `.wxml` file:

   ```html
   <agent-ui agentConfig="{{agentConfig}}" showBotAvatar="{{showBotAvatar}}" chatMode="{{chatMode}}" modelConfig="{{modelConfig}}"></agent-ui>
   ```

4. Put the configuration from step 3 of [Quick start](#quick-start) in `data` of the page's `.js` file.

## References

- [Mini Program Integration](https://docs.cloudbase.net/en/ai/model/miniprogram-access)
- [WeChat Mini Program Basic Library API (wx.cloud.extend.AI)](https://docs.cloudbase.net/en/ai/sdk-reference/wxExtendAi)
- [Available models list](https://docs.cloudbase.net/en/ai/available-models)
- [Deprecated models list](https://docs.cloudbase.net/en/ai/deprecated-models)
