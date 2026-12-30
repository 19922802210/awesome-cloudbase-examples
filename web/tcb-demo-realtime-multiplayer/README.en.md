[中文](./README.md) | English

# CloudBase Multiplayer

An open-source multiplayer collaboration example for [CloudBase PostgreSQL real-time push (Realtime)](https://docs.cloudbase.net/database/postgresql/realtime). Open several browser tabs at the same time to see other visitors' cursors, online avatars, a shared chat room, floating emoji reactions and real-time heartbeat latency, all in real time.

## What this example demonstrates

- **Presence (online status)** – The colored avatar stack in the top-right corner shows the visitors currently online in real time. Realtime automatically tracks connection status and notifies everyone in the channel when someone joins, leaves or disconnects unexpectedly. See the [Presence documentation](https://docs.cloudbase.net/api-reference/webv3/realtime/presence).
- **Broadcast (instant broadcast)** – Full-screen real-time cursors (throttled to 50ms) and floating emoji reactions fan out to everyone in the room through low-latency Broadcast, without being written to the business database; the bottom-left corner shows the WebSocket heartbeat latency (`Latency`) in real time through `realtime.onHeartbeat()`. See the [Broadcast documentation](https://docs.cloudbase.net/api-reference/webv3/realtime/broadcast).
- **Broadcast from Database (database-triggered broadcast)** – After a chat message is written to the `public.multiplayer_messages` table, a PostgreSQL trigger calls `realtime.send()` to write it to `realtime.messages` (combined with the private channel broadcast and deduplicated by message ID). See [`cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql`](./cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql).
- **Broadcast Replay (history replay)** – The chat channel has private mode and history replay enabled (up to 10 messages from the last 12 hours). When you join or refresh the page, the most recent messages are replayed automatically and marked with semi-transparent bubbles.
- **Authorization (private channel authorization)** – The chat channel has `private: true` enabled. The server rejects unauthorized access by default, and a row-level security (RLS) policy on the `realtime.messages` table must allow access before a client can subscribe to the channel and send or receive messages. See the [Realtime access policy documentation](https://docs.cloudbase.net/database/postgresql/realtime#authorization).

> Shortcuts: on the canvas, press `Enter` to quickly focus the chat box and press `ESC` to unfocus it; click **双开体验** ("Try it in two windows") in the top-left corner to open a second window with one click and compare the sync effect.

## Preview and feature mapping

All of the following screenshots were captured in multi-client tests connected to a real CloudBase PostgreSQL + Realtime environment, and each one corresponds to a different real-time push capability:

### 1. Overview of real-time sync between two windows on one screen (Presence + Broadcast + private chat + heartbeat latency measurement)

![Real-time sync comparison between two windows on one screen](./docs/screenshots/05-dual-window-sync.png)

- **Corresponding features**:
  - **Presence (online status sync)**: The top-right corners of both the left and the right window show the same colored avatar stack of 4 online visitors. Whenever any window joins, closes or loses its network connection, the server automatically broadcasts the update (see [`src/hooks/use-realtime-presence-room.ts`](./src/hooks/use-realtime-presence-room.ts)).
  - **Broadcast (instant multi-client broadcast)**: When the light window on the left sends a message or moves the mouse, the dark window on the right shows the corresponding cursor and chat bubble within milliseconds.
  - **Heartbeat real-time latency monitoring**: The bottom-left corner listens to the WebSocket heartbeat RTT through `realtime.onHeartbeat()`; the values measured on the two clients are `32ms` and `35ms` (see [`src/hooks/use-realtime-latency.ts`](./src/hooks/use-realtime-latency.ts)).

### 2. Full first-screen view: online avatar stack, multiple cursors throttled to 50ms, and the private chat room

![Multiplayer collaboration on the full first screen](./docs/screenshots/01-overview-multiplayer.png)

- **Corresponding features**:
  - **Presence (`multiplayer:presence-room`)**: 3 visitors are online at the same time, and the top-right corner renders their online avatars in the matching colors in real time.
  - **Broadcast real-time cursors (`multiplayer:cursor-room`)**: Mouse coordinates are broadcast with 50ms throttling (`ack: false, self: false`). When a new member joins, each client automatically resends its own cursor position, and when a member leaves, the leftover cursor is cleaned up immediately (see [`src/hooks/use-realtime-cursors.ts`](./src/hooks/use-realtime-cursors.ts)).
  - **Authorization (private channel authorization)**: The chat channel `multiplayer:chat-room` has `private: true` enabled. A client can subscribe and send or receive messages only after it passes the RLS policy check on `realtime.messages` defined in [`cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql`](./cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql).

### 3. Broadcast instant broadcast: low-latency floating emoji reactions

![Instant broadcast of floating emoji reactions](./docs/screenshots/02-emoji-reactions.png)

- **Corresponding features**:
  - **Broadcast (in-memory, low-latency fan-out)**: After you click one of the 8 emoji buttons below the chat box, an `emoji` event is broadcast directly through the private channel (both binary `ArrayBuffer` and JSON payloads are supported). It triggers the floating animation on every online client in the room at the same time, without writing to business tables and with no database write overhead (see [`src/hooks/use-realtime-chat.ts`](./src/hooks/use-realtime-chat.ts) and [`src/components/FloatingReactions.tsx`](./src/components/FloatingReactions.tsx)).

### 4. Broadcast from Database + Broadcast Replay: new members automatically get the message history replayed

![Database-triggered broadcast and message history replay](./docs/screenshots/03-broadcast-replay.png)

- **Corresponding features**:
  - **Broadcast from Database (database-triggered broadcast)**: A chat message is first written to the `public.multiplayer_messages` table when it is sent. A PostgreSQL `AFTER INSERT` trigger then calls `realtime.send()` to write it to `realtime.messages` and push it to the private channel, and the frontend automatically deduplicates by message `id` (see [`cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql`](./cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql)).
  - **Broadcast Replay (history broadcast replay)**: The `multiplayer:chat-room` subscription is configured with a `replay` window of up to 10 messages from the last 12 hours. After the 4th visitor enters the room, they automatically receive the message history without any extra database query call (**the semi-transparent bubbles at the top of the image**, `meta.replayed === true`), clearly distinguished from the real-time messages just sent (**the solid black bubbles below**).

### 5. Dark mode and multi-client interaction details

![Multiplayer online collaboration in dark mode](./docs/screenshots/04-dark-mode-multiplayer.png)

- **Corresponding features**:
  - Shows the complete look of the dark theme (it supports switching among three states, `Light / Dark / System`; see [`src/components/ThemeSwitcher.tsx`](./src/components/ThemeSwitcher.tsx)): online avatars of 4 people, 3 remote colored cursors, history replay bubbles and real-time message bubbles, and the `Latency: 35ms` heartbeat indicator.

## Quick start

1. Prepare a Tencent CloudBase environment with **PostgreSQL** enabled, install and log in to the [CloudBase CLI](https://docs.cloudbase.net/cli-v1/install) (`npm i -g @cloudbase/cli && tcb login`), and in the project directory use the CLI to enable Realtime directly and apply the versioned database migrations (no need to paste SQL into the console manually):

   ```bash
   # ① 若尚未开启 Realtime，先一键开通
   tcb db pg realtime enable -e <envId>

   # ② 预览待执行的数据库迁移计划（初始化消息表、realtime.send() 触发器与 realtime.messages 私有频道 RLS）
   tcb db pg migration up -e <envId> --dry-run

   # ③ 应用迁移并核对远端迁移记录
   tcb db pg migration up -e <envId>
   tcb db pg migration list -e <envId>
   ```

   > If you need to troubleshoot in an environment where a business table with the same name already exists, you can first check the table structure with `tcb db execute -e <envId> --sql "SELECT column_name, data_type FROM information_schema.columns WHERE table_name = 'multiplayer_messages'"`.

2. Copy `.env.example` to `.env.local` and fill in the environment ID and the client Publishable Key (get it in the console under **环境管理 > API Key 配置** ("Environment Management > API Key Configuration")):

   ```bash
   cp .env.example .env.local
   ```

3. Install the dependencies and start the development server (default `http://127.0.0.1:5175`):

   ```bash
   npm install
   npm run dev
   ```

> **CloudBase adaptation notes**
> - The system has already created `realtime.messages` automatically and enabled RLS on it, so you don't need to run `ALTER TABLE realtime.messages ENABLE ROW LEVEL SECURITY`.
> - The migration script uses idempotent create statements without `DROP` and grants access only to the `multiplayer:chat-room` channel, so it doesn't affect other private channel features in the same environment. Inside the trigger, `set_config('TimeZone', 'UTC', true)` makes sure that `inserted_at` lines up with the server's UTC Replay window.

## Tech stack and directory structure

- **Tech stack**: React 19 · TypeScript · Vite 6 · Tailwind CSS · `@cloudbase/js-sdk` (`app.rdb()` + `app.realtime()`)
- **Core directories**:
  - `cloudbaserc.json` – Declarative deployment configuration (declares `database.migrations` and `hosting`)
  - `cloudbase/migrations/20261208050000_init_multiplayer_realtime.sql` – Versioned database migration (message table, `realtime.send()` trigger and private channel RLS policy on `realtime.messages`)
  - `src/lib/cloudbase.ts` – CloudBase SDK initialization
  - `src/hooks/` – `use-realtime-presence-room`, `use-realtime-cursors`, `use-realtime-chat`, `use-realtime-latency`
  - `src/components/` – Online avatar stack, real-time cursors, private chat room, floating emoji reactions, latency indicator and theme switcher

## Declarative deployment to CloudBase

The project root already includes [`cloudbaserc.json`](./cloudbaserc.json), so `tcb deploy` can automatically orchestrate **database migration (`database`) → static hosting (`hosting`)** in dependency order:

```bash
# 1. 本地构建前端产物
npm run build

# 2. 预览完整变更计划（含数据库迁移与静态托管）
tcb deploy -e <your-env-id> --dry-run

# 3. 执行声明式部署
tcb deploy -e <your-env-id>
```

> If you only need to upload to static hosting on its own, you can also run `tcb hosting deploy dist -e <your-env-id>`.

## Learn more

- [CloudBase PostgreSQL real-time push (Realtime) product documentation](https://docs.cloudbase.net/database/postgresql/realtime) – Concepts, console configuration, permissions and monitoring
- [Realtime quick start (Web SDK)](https://docs.cloudbase.net/api-reference/webv3/realtime/quick-start) – Initialization and connection management
- [Broadcast guide](https://docs.cloudbase.net/api-reference/webv3/realtime/broadcast) – Client broadcast, HTTP broadcast and Broadcast Replay
- [Presence guide](https://docs.cloudbase.net/api-reference/webv3/realtime/presence) – Online status tracking and sync
- [Private channel access policy (Authorization)](https://docs.cloudbase.net/database/postgresql/realtime#authorization) – Fine-grained authorization based on `realtime.messages` RLS
- [PostgreSQL versioned migrations (CLI)](https://docs.cloudbase.net/cli-v1/db/postgresql/migration-up) – `tcb db pg migration up` command reference
- [Execute SQL (CLI)](https://docs.cloudbase.net/cli-v1/db/postgresql/execute) – `tcb db execute` command reference
- [Declarative deployment (CLI)](https://docs.cloudbase.net/cli-v1/declarative-deploy/deploy) – `cloudbaserc.json` and `tcb deploy` command reference
- [Enable the Realtime service (CLI)](https://docs.cloudbase.net/cli-v1/db/postgresql/realtime-enable) – `tcb db pg realtime enable` command reference

## License

MIT
