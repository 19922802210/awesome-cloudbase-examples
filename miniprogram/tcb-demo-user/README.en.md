[中文](./README.md) | English

# Mini Program User Management DEMO

A user login and registration DEMO based on mini program CloudBase

![Preview](https://ask.qcloudimg.com/draft/1011618/piih5pivk8.png)

## Project structure

```
|- client 小程序客户端代码
    |- components
        |- login 登录/注册自定义组件的相关逻辑
    |- pages
        |- index
        |- main 登录之后主页

|- cloud 云端代码
    |- database 数据库
    |- functions 云函数代码
        |- verifyIdentity   verifyIdentity
            |- lib      一些工具函数
                |- db.js  数据库初始化
                |- res.js 响应数据构造函数
            |- index.js 云函数入口
            |- config
                |- index.js   配置项
                |- example.js 配置样例项
            |- package.json   依赖项
        |- loginSteam   处理登录注册注销
            |- lib      一些工具函数
                |- db.js  数据库初始化
                |- res.js 响应数据构造函数
                |- create_session.js 生成自定义态的session
            |- index.js 云函数入口
            |- config
                |- index.js   配置项
                |- example.js 配置样例项
            |- package.json   依赖项
```
## Preview the DEMO

### Download or clone the code package
```javascript
git clone https://github.com/TencentCloudBase/tcb-demo-user.git
```

### Fill in the mini program appid
Use [WeChat DevTools](https://developers.weixin.qq.com/miniprogram/dev/devtools/devtools.html) to open the code repository you downloaded in the previous step, and fill in the mini program's appid (you must fill in an appid to use CloudBase capabilities).

### Create collections
In the CloudBase console, create two `collection`s, `users` and `status`, to store the login state and the user profiles.

### Fill in the CloudBase environment ID

For the cloud function configuration, refer to `example.js` in the `cloud/functions下/**/config` directory and create an `index.js` file with the relevant configuration; for configuration details, see `example`.

In this demo, the validity period of the custom login state combines the validity period set in the configuration of the `loginRegister` function with the validity period of WeChat's `session_key`. The database stores the maximum validity period of the current `session` (you can configure it in the corresponding `config.js` of `loginRegister`), and the client also checks in `onLoad` whether the `session` is still valid. [Documentation reference](https://developers.weixin.qq.com/miniprogram/dev/framework/open-ability/login.html)

### Install dependencies and upload the cloud functions
Use `npm i --production` to install the dependencies for `loginRegister` and `verifyIdentity`, and when that's done, upload the two cloud functions in the development `IDE`.

## Try it out
Click “预览” ("Preview") in the mini program development IDE and scan the code with WeChat to try it out
