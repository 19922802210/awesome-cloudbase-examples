[中文](./README.md) | English

# wechat-notify

A cloud function that receives WeChat callbacks — it only prints the headers + body, so you can easily see the actual format of the messages pushed by the Integration Center.

> 💡 This example **only prints and returns `success`**; it doesn't do any business processing. For scenarios such as passively replying to user messages, refer to the official WeChat documentation and integrate it yourself.

## Endpoints

| Method | Path | Description |
|------|------|------|
| GET | `/` | Health check |
| POST | `/wechat/notify` | Callback entry point (prints, then returns success) |

## Directory structure

```
wechat-notify/
├── routes/
│   └── notify.js       # POST /wechat/notify 路由
├── app.js              # Express 主应用
├── index.js            # 云函数入口
├── bin/www             # 本地启动脚本
├── scf_bootstrap       # SCF 启动脚本
└── Dockerfile
```

## How it works

```
微信服务器
    ↓ 推送事件（消息 / 关注 / 菜单点击等）
微信集成中心网关（平台侧）
    ↓ 验签、解密、转换
    ↓ POST /wechat/notify
wechat-notify
    ↓ console.log(headers, body)
    → 返回 "success"
```

## Callback response

After the WeChat server pushes a message or event, it requires a response **within 5 seconds**; otherwise it drops the connection and **retries 3 times**.

This example always returns `"success"`, which means the message has been received, so WeChat doesn't retry.

To handle more scenarios (passively replying to user messages, message deduplication, etc.), refer to the official WeChat documentation:

> 📖 [Receiving standard messages](https://developers.weixin.qq.com/doc/service/guide/product/message/Receiving_standard_messages.html) · [Passively replying to user messages](https://developers.weixin.qq.com/doc/service/guide/product/message/Passive_user_reply_message.html)

## Local development

```bash
cd functions/wechat-notify
npm install
npm start
# 访问 http://localhost:3000
```

### Simulate a callback

```bash
curl -X POST http://localhost:3000/wechat/notify \
  -H "Content-Type: application/json" \
  -d '{
    "MsgType": "text",
    "Content": "你好",
    "FromUserName": "oXXXX_user_openid",
    "ToUserName": "gh_xxxx",
    "CreateTime": 1700000000,
    "MsgId": "1234567890"
  }'
```

## Deployment

```bash
tcb fn deploy wechat-notify
```

## Reuse as a template

You can copy this function directly to create other callback receivers (just rename it):

```bash
cp -r functions/wechat-notify functions/wechat-notify-channels
# 修改 app.js 中路径重写的 prefix 为新函数名
```

The only place you need to change: in `app.js`, change `const prefix = '/wechat-notify'` to the new function name.
