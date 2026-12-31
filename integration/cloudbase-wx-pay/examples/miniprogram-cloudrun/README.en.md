[中文](./README.md) | English

# WeChat Mini Program Payment Example (CloudBase Run callContainer Version)

A WeChat mini program payment template that uses **wx.cloud.callContainer** to call the pay-common backend on CloudBase Run (Cloud Run).

## Differences from the cloud function version

| Feature | Cloud function version (`miniprogram/`) | CloudBase Run version (this template) |
|------|--------------------------|------------------|
| **Call method** | `wx.cloud.callHTTPFunction` | `wx.cloud.callContainer` |
| **Routing** | Express standard path `path: '/wx-pay/<action>'` | Express standard RESTful paths |
| **Response format** | Returns `{ code, msg, data }` directly | Returns `{ code, msg, data }` directly |
| **Authentication** | The platform injects `x-wx-openid` automatically | The platform injects `x-wx-openid` automatically |
| **Performance** | Slower cold starts | Always-on container, fast responses |
| **Cost** | Billed by number of calls | Billed by container running time |
| **npm dependencies** | None (uses the built-in SDK) | None (uses the built-in SDK) |
| **Use cases** | Low-frequency calls, quick prototypes | High-frequency services, production environments |

## Features

### Ordering and payment
- JSAPI order → open WeChat Pay → payment succeeds
- Query the order status
- Close unpaid orders (checks the status automatically to avoid closing a paid order by mistake)
- Request a refund (full refund; queries first, then confirms)
- Query the refund progress

### Merchant transfers
- Initiate a merchant transfer (small amounts of 0.3 – 2000 yuan that need no encryption)
- Open the `wx.requestMerchantTransfer` page where the user confirms receipt
- Query the transfer bill status

## Prerequisites

- ✅ pay-common has been deployed to CloudBase Run
- ✅ WeChat DevTools base library version ≥ 3.15.2 (already set to 3.15.2 in `project.config.json`)
- ✅ WeChat Pay merchant onboarding is complete and the merchant is configured in pay-common

> 💡 **No extra configuration needed**: callContainer mode doesn't need a CloudBase Auth identity source, a server domain allowlist or any npm dependencies.

## Quick start

### 1. Change the configuration

**`app.js`**:
```javascript
const ENV_ID = 'YOUR_ENV_ID'         // 云开发环境 ID
const SERVICE_NAME = 'pay-common'     // 云托管服务名称
```

**`project.config.json`** (replace `YOUR_ENV_ID` and `YOUR_APPID` with your own environment ID and mini program AppID; `app.js` warns while `YOUR_ENV_ID` is still in place):
```json
{
  "appid": "YOUR_APPID"
}
```

### 2. Run

Just open the project in WeChat DevTools. **There is no need to install dependencies or build npm**.

## File structure

```
miniprogram-cloudrun/
├── app.js                    # 入口：wx.cloud.init() + 全局配置
├── app.json                  # 小程序页面配置
├── project.config.json       # 微信开发者工具项目配置
├── project.private.config.json
├── sitemap.json
├── README.md                 # 本文档
└── pages/
    └── pay/
        ├── pay.js            # 支付页面逻辑（下单/查单/关单/退款/转账）
        ├── pay.wxml          # 支付页面模板
        └── pay.wxss          # 支付页面样式
```

## Architecture

```
┌─────────────────┐                          ┌──────────────────┐
│  微信小程序       │   wx.cloud.callContainer  │  云托管容器       │
│  (本模板)        │  ──── POST /wx-pay/* ───→ │  (pay-common)    │
│                 │  ←─── { code, msg, data } │                  │
│  app.js         │                          │  读取 x-wx-openid │
│  └ wx.cloud.init│    平台自动注入 header:     │  调用微信支付 API  │
│                 │    x-wx-openid            │                  │
│  pay.js         │    x-wx-source            │                  │
│  └ callContainer│    x-wx-appid             │                  │
└─────────────────┘                          └──────────────────┘
```

### How callContainer works

1. The frontend calls `wx.cloud.callContainer()` and specifies the target CloudBase Run service with the `X-WX-SERVICE` header
2. The WeChat platform automatically injects trusted headers (`x-wx-openid`, `x-wx-source`, `x-wx-appid`)
3. The backend gets the user's identity directly from the `x-wx-openid` header. **The frontend doesn't need to pass in the openid; it is secure and trustworthy, and the client can't forge it**
4. The backend uses the openid to call the WeChat Pay API

## API endpoints

**Call method**: `wx.cloud.callContainer({ path: '/wx-pay/<action>' })`

| Path | Method | Description |
|------|------|------|
| `/wxpay_order` | POST | JSAPI / mini program payment order |
| `/wxpay_order_h5` | POST | H5 payment order |
| `/wxpay_order_native` | POST | Native QR code payment |
| `/wxpay_query_order_by_out_trade_no` | POST | Query an order (merchant order number) |
| `/wxpay_query_order_by_transaction_id` | POST | Query an order (WeChat order number) |
| `/wxpay_close_order` | POST | Close an order |
| `/wxpay_refund` | POST | Request a refund |
| `/wxpay_refund_query` | POST | Query a refund |
| `/wxpay_transfer` | POST | Merchant transfer |
| `/wxpay_transfer_bill_query` | POST | Query a transfer bill |

## Authentication

### callContainer automatic authentication (recommended)

In callContainer mode, the WeChat platform automatically injects the `x-wx-openid` header, so the frontend doesn't need to pass in any user identity information:

```javascript
// 前端 —— 无需传 openid，平台自动注入
wx.cloud.callContainer({
  config: { env: 'your-env-id' },
  path: '/wx-pay/wxpay_order',
  method: 'POST',
  header: {
    'X-WX-SERVICE': 'pay-common',
    'Content-Type': 'application/json',
  },
  data: {
    description: '测试商品',
    amount: { total: 100, currency: 'CNY' },
    // ❌ 不需要传 payer.openid，后端从 x-wx-openid header 自动获取
  },
})
```

```javascript
// 后端 —— 直接读取可信 header
const openid = req.headers['x-wx-openid']
```

> ✅ Compared with the Bearer token approach, callContainer mode needs no login flow, and the openid is injected by the platform and can't be forged by the client, so it is more secure.

## FAQ

| Problem | Cause | Solution |
|------|------|------|
| `wx.cloud.callContainer is not a function` | The base library version is too old | Set `libVersion` in `project.config.json` to `3.15.2` or higher |
| openid is empty | WeChat isn't logged in on the real device / no openid is set in DevTools | Debug on a real device, or set a simulated openid in DevTools |
| The call times out | The CloudBase Run container hasn't started | Check that the container is running normally; the first call may have to wait for a cold start |
| Returns 404 | Wrong path or wrong service name | Check that `X-WX-SERVICE` and `path` are correct |

## Deployment checklist

- [ ] The CloudBase Run service is deployed and running normally
- [ ] Environment variables are configured (`WX_APP_ID`, `WX_MCH_ID`, etc.)
- [ ] `ENV_ID` in `app.js` has been replaced with the actual environment ID
- [ ] `appid` in `project.config.json` has been replaced with the mini program AppID
- [ ] The WeChat Pay callback URL is set to the CloudBase Run domain

## Notes

- ⚠️ **Amount security**: In the example, the amount is taken from frontend input and is for testing only. **In production, you must query the amount from the backend database**.
- Merchant transfers of ≥ 2000 yuan require implementing RSA encryption of `user_name`; this template only supports small amounts that need no encryption.
- If `ENV_ID` hasn't been changed, a prompt saying that the configuration isn't complete pops up at startup.
- Base library requirement: ≥ 3.15.2.

## Related documentation

- [wx.cloud.callContainer documentation](https://developers.weixin.qq.com/miniprogram/dev/wxcloudservice/wxcloud/reference-sdk-api/container/Cloud.callContainer.html)
- [CloudBase Run documentation](https://docs.cloudbase.net/run/introduction)
- [WeChat Pay API v3](https://pay.weixin.qq.com/wiki/doc/apiv3/index.shtml)
