[中文](./readme.md) | English

![awesome-cloudbase-examples](https://socialify.git.ci/TencentCloudBase/awsome-cloudbase-examples/image?font=Inter&forks=1&owner=1&pattern=Circuit+Board&stargazers=1)

# Awesome CloudBase Examples

> A curated list of Tencent CloudBase (TCB) example projects and resources

[CloudBase (Tencent CloudBase, TCB)](https://cloud.tencent.com/product/tcb) is a cloud-native, integrated development environment and tool platform provided by Tencent Cloud. It gives developers highly available, automatically scaling backend cloud services, including compute, storage, hosting and other capabilities, and can be used to build application systems for many kinds of scenarios.

## Contents

- [Awesome CloudBase Examples](#awesome-cloudbase-examples)
  - [Contents](#contents)
  - [📚 Official Resources](#-official-resources)
  - [💡 Example Projects](#-example-projects)
    - [🌐 Web Apps](#-web-apps)
    - [📱 Mini Programs](#-mini-programs)
    - [🔄 Cross-Platform Apps](#-cross-platform-apps)
    - [⚡ Function-Based CloudBase Run](#-function-based-cloudbase-run)
    - [⚡ CloudBase Run](#-cloudbase-run)
    - [🤖 AI Agent Services](#-ai-agent-services)
    - [🔗 MCP Server](#-mcp-server)
    - [🔧 Low-Code Apps](#-low-code-apps)
  - [🤝 Contribution Guide](#-contribution-guide)
  - [📞 Contact Us](#-contact-us)
  - [📄 License](#-license)

## 📚 Official Resources

- [CloudBase website](https://tcb.cloud.tencent.com) - Official Tencent CloudBase product website
- [CloudBase console](https://tcb.cloud.tencent.com/dev) - CloudBase management console
- [CloudBase product documentation](https://cloud.tencent.com/document/product/876) - Official documentation
- [CloudBase technical documentation](https://docs.cloudbase.net/) - Technical documentation

## 💡 Example Projects

### 🌐 Web Apps

- [Realtime Multiplayer Collaborative Canvas](./web/tcb-demo-realtime-multiplayer) - A multiplayer real-time collaborative canvas example built with React + Vite + CloudBase PostgreSQL & Realtime. It fully demonstrates Presence online avatars, real-time cursors throttled to 50ms, Broadcast from Database (PG trigger `realtime.send()`), RLS authorization for private channels, Broadcast Replay history playback, floating emoji reactions, and real-time heartbeat latency monitoring.
- [Art Exhibition Booking System](./web/art-exhibition) - An art exhibition booking system developed entirely through **AI coding**, with booking features, an admin dashboard and more. [![AI Builder](https://img.shields.io/badge/AI%20Builder-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://tcb.cloud.tencent.com/dev#/ai-builder) [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Overcooked Real-Time Online Battle](./web/overcooked-game) -
  An Overcooked online multiplayer battle web mini game developed entirely through **AI coding**, built with React + Phaser.js + Tencent CloudBase. It shows the complete process of AI-assisted development of an online multiplayer battle game. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)

- [Gomoku Real-Time Online Battle](./web/gomoku-game) -
  A real-time online multiplayer Gomoku app developed entirely through **AI coding**, built with Vue 3 + Vite + Tencent CloudBase. It shows the complete process of AI-assisted full-stack app development. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [E-Commerce Admin Dashboard](./web/ecommerce-management-backend) -
  An e-commerce admin dashboard app developed entirely through **AI coding**, built with React + Vite + Tencent CloudBase. It shows the process of AI-assisted development of an admin app, including how to connect to the CloudBase database. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Simple CRM](./web/simple-crm) -
  A modern customer relationship management system developed entirely through **AI coding**, built with React + Vite + Tencent CloudBase. It shows the complete process of AI-assisted full-stack app development. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [React App Template](./web/cloudbase-react-template) - A CloudBase app template based on React [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Vue App Template](./web/cloudbase-vue-template) - A CloudBase app template based on Vue [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [File Upload and Download](./web/tcb-demo-files) - CloudBase file storage example

### 📱 Mini Programs

- [Virtual Payment Example (Individual Entity)](./miniprogram/virtualpay-demo) - A reference example of WeChat CloudBase + virtual payment (direct item purchase) for mini programs registered to an individual entity: order signing, launching payment with `wx.requestVirtualPayment`, delivery callbacks, order queries and refunds. **For reading and reference only; it cannot go live as is** (callbacks are not signature-verified, and order queries / refunds do not check order ownership)
- [Mini Program Store](./miniprogram/tcb-shop-ai-generate) - An e-commerce mini program developed entirely through **AI coding** and based on WeChat mini program CloudBase [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)

- [Dating Course Mini Program](./miniprogram/dating) - A dating course booking mini program developed entirely through **AI coding**, built with WeChat mini program + Tencent CloudBase. It shows the complete process of AI-assisted full-stack app development. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Short Video Mini Program](./miniprogram/cloudbase-ai-video) - A TikTok-style short video browsing mini program developed entirely through **AI coding** and based on WeChat mini program CloudBase, with complete video browsing, publishing and user management features. [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Mini Program App Template](./miniprogram/cloudbase-miniprogram-template) - Mini program CloudBase app template [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [AgentUI](./miniprogram/tcb-agent-ui) - CloudBase Agent UI intelligent AI chat mini program
- [AI Camera](./miniprogram/tcb-demo-AICamera) - An AI camera mini program based on CloudBase
- [Blog](./miniprogram/tcb-demo-blog) - A blog mini program based on CloudBase
- [Forum](./miniprogram/tcb-demo-bbs) - A forum mini program based on CloudBase
- [Food Map](./miniprogram/tcb-demo-foodmap) - A food map mini program based on CloudBase
- [Confession Wall](./miniprogram/tcb-demo-hole) - A confession wall mini program based on CloudBase
- [Business Card Mini Program](./miniprogram/tcb-demo-namecard) - A business card mini program based on CloudBase
- [OCR Recognition](./miniprogram/tcb-demo-ocr) - An OCR text recognition mini program based on CloudBase
- [Subscription Messages](./miniprogram/tcb-demo-subscribeMessage) - A subscription message example based on CloudBase
- [SMS Verification Code](./miniprogram/tcb-demo-sms) - An SMS verification code example based on CloudBase
- [Security Example](./miniprogram/tcb-demo-sec) - An example of security features based on CloudBase
- [Video App](./miniprogram/tcb-demo-video) - A video app example based on CloudBase
- [User Management](./miniprogram/tcb-demo-user) - A user management example based on CloudBase
- [Sports Events](./miniprogram/tcb-demo-sports) - A sports events mini program based on CloudBase
- [Breakfast Shop](./miniprogram/tcb-demo-breakfast) - A breakfast shop mini program based on CloudBase
- [Bullet Comment App](./miniprogram/tcb-demo-danmu) - A bullet comment app example based on CloudBase
- [Photo Album App](./miniprogram/tcb-demo-album) - A photo album app example based on CloudBase
- [Avatar Editor](./miniprogram/tcb-demo-avatar) - An avatar editor example based on CloudBase
- [Jump from a Mini Program to WeChat Shop](./miniprogram/tcb-demo-mpToWxStore) - An example of jumping from a mini program to WeChat Shop
- [Message Push](./miniprogram/tcb-demo-messsend) - A message push example based on CloudBase
- [Greetings Mini Program](./miniprogram/tcb-demo-happy) - A greetings mini program based on CloudBase
- [Store Example](./miniprogram/tcb-shop) - A store mini program based on CloudBase
- [Official Website Template](./miniprogram/tcb-official-website) - An official website template mini program based on CloudBase
- [Subscription Messages](./miniprogram/subscription-message) - Subscription message example

### 🔄 Cross-Platform Apps

- [UniApp App Template](./universal/cloudbase-uniapp-template) - A CloudBase cross-platform app template based on UniApp, which can be compiled to H5, WeChat mini programs, Douyin mini programs, Alipay mini programs and native apps (iOS/Android) [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)
- [Soul Chat](./universal/soul-chat) - A random-matching anonymous chat app based on UniApp [![AI ToolKit](https://img.shields.io/badge/AI%20ToolKit-🤖-blue?style=flat&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTYiIGhlaWdodD0iMTYiIHZpZXdCb3g9IjAgMCAxNiAxNiIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTTggMkM0LjY4NjMgMiAyIDQuNjg2MyAyIDhTNC42ODYzIDE0IDggMTRTMTQgMTEuMzEzNyAxNCA4UzExLjMxMzcgMiA4IDJaTTggMTJDNS43OTA5IDEyIDQgMTAuMjA5MSA0IDhTNS43OTA5IDQgOCA0UzEyIDUuNzkwOSAxMiA4UzEwLjIwOTEgMTIgOCAxMloiIGZpbGw9IndoaXRlIi8+CjxwYXRoIGQ9Ik04IDZDNi44OTU0IDYgNiA2Ljg5NTQgNiA4UzYuODk1NCA5IDggOVM5IDguMTA0NiA5IDhTOC4xMDQ2IDYgOCA2WiIgZmlsbD0id2hpdGUiLz4KPC9zdmc+)](https://github.com/TencentCloudBase/CloudBase-AI-ToolKit)

- [React Native App Example](./universal/cloudbase-rn-demo) - A CloudBase cross-platform app example based on React Native, supporting iOS and Android

- [Flutter App Example](./universal/cloudbase-flutter-demo) - A CloudBase cross-platform app example based on Flutter, supporting iOS, Android and Web

- [Cocos App Example](./universal/cloudbase-cocos-demo) - A CloudBase cross-platform app example based on Cocos Creator, supporting iOS, Android and Web

### ⚡ Function-Based CloudBase Run

- [TypeScript Multiple Functions](./cloudrunfunctions/ts-multiple-functions) - A multi-function example based on TypeScript
- [Full-Stack Project](./cloudrunfunctions/fullstack-project) - A cloud function full-stack project example
- [Message Center](./cloudrunfunctions/message-center) - A message center example based on cloud functions

### ⚡ CloudBase Run

- [SSE Example](./cloudbaserun/sse-demo) - An example of CloudBase Run returning content over the SSE protocol
- [Spring Cloud Example](./cloudbaserun/spring-cloud-docker-demo) - An example of building microservices with SpringCloud
- [Cloud-Based Development Environment](./cloudbaserun/deploy-code-server) - An example of deploying and running a cloud-based development environment on CloudBase Run

### 🤖 AI Agent Services

- [DeepSeek Agent](./cloudrunfunctions/deepseek-agent) - DeepSeek LLM Agent example
- [Mastra Agent](./cloudrunfunctions/mastra-agent) - Mastra Agent example
- [Yuanqi Agent](./cloudrunfunctions/yuanqi-agent) - Yuanqi Agent example
- [Blank Agent Template](./cloudrunfunctions/empty-agent) - Blank Agent template
- [LLM Weather Agent](./cloudrunfunctions/llm-based-weather-agent) - A weather Agent example based on an LLM
- [Tencent Cloud Agent Development Platform Agent](./cloudrunfunctions/lke-agent) - Tencent Cloud Agent Development Platform Agent example
- [n8n Agent](./cloudrunfunctions/n8n-agent) - An Agent example that integrates with n8n workflows
- [CloudBase Agent](./cloudrunfunctions/cloudbase-agent) - An Agent example on a function-based CloudBase Run service
- [LangChain Agent](./cloudrunfunctions/langchain-agent) - An Agent example developed with the LangChain framework
- [LangGraph Agent](./cloudrunfunctions/langgraph-agent) - An Agent example developed by integrating with the LangGraph framework

### 🔗 MCP Server

- [Hunyuan 3D MCP](./cloudrunfunctions/cloudrun-mcp-hunyuan-3d) - Hunyuan 3D generation MCP example
- [Manus MCP](./cloudrunfunctions/cloudrun-mcp-mini-manus) - Manus MCP example
- [Mock Hospital MCP](./cloudrunfunctions/cloudrun-mcp-mock-hospital) - Mock hospital MCP example

### 🔧 Low-Code Apps

- [Cloud Function for Sub-Form Scenarios](./cloudrunfunctions/subtable-management) - Cloud function example for sub-form scenarios

## 🤝 Contribution Guide

Contributions of more high-quality CloudBase examples are welcome! Please read our [contribution guide](CONTRIBUTING.md) to learn about the project structure and how to submit your example project.

## 📞 Contact Us

For more CloudBase tips and news from the broader front-end and Serverless industry, scan the QR code to follow us:

<p align="center">
    <img src="https://puui.qpic.cn/vupload/0/20190603_1559545575934_lettsbvkvdn.jpeg/0" width="200px">
</p>

## 📄 License

MIT
