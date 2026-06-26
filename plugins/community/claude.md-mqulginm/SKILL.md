# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

> **Rule docs** (Vietnamese, read before editing the relevant area):
>
> - Code / architecture: `docs/rules/shopmanager-dev.md`, `docs/rules/drizzle-sequelize-sync.md`
> - Security / credential: `docs/rules/security.md`
> - Automation (Playwright, webview): `docs/rules/automation.md`
> - Setup / install: `docs/rules/setup.md`
> - Release / build: `docs/rules/release.md`
> - Migration (table, model, route, IPC): `docs/rules/migration.md`
> - **Panel bridge / IPC (Vue3)**: `docs/rules/panel-bridge.md` — đọc trước khi thêm/sửa bridge, RPC, IPC cho panel `src/renderer-panel/`
> - Debug / troubleshoot: `docs/rules/debug.md`
> - Setting / Config popup: `docs/rules/setting-popup.md` (electron-store), `docs/rules/config-popup.md` (localStorage)
> - **UI / design system / brand**: `DESIGN.md` (root) — bắt buộc đọc trước khi viết/sửa UI Vue. Wrapper rule: `docs/rules/design.md`

## UI Target — Vue 2 (mặc định) vs Vue 3 (`src/renderer-panel/`)

- **Mặc định vẫn là Vue 2** (`src/renderer/vue/`, Options API, Element UI). Mọi yêu cầu UI/feature làm trên Vue 2 trừ khi user nói khác.
- **Vue 3 (`src/renderer-panel/`) chỉ dùng khi user CHỦ ĐỘNG quyết định** — tức user nói rõ "làm trên Vue 3 / Vue3 / renderer-panel". KHÔNG tự suy diễn chuyển sang Vue 3.
- Một số tính năng về sau **có thể** phát triển trên Vue 3, nhưng việc đó **do user quyết từng lần**, không phải quy ước tự động.
- Khi đã được chỉ định làm trên Vue 3: project độc lập **Vue 3 + Vite + TypeScript + Pinia + vue-i18n**, cấu trúc `src/{App.vue, main.ts, router/, pinia/, i18n/, components/, views/, bridge/}`, dùng **Composition API + `<script setup lang="ts">`**.

## Project Snapshot

- App type: Electron 18.3.6 desktop app (main + renderer processes), `shop-manager` v3.4.1
- **Frontend — TWO stacks** (see "UI Target" above):
  - Main renderer (`src/renderer/vue/`): **Vue 2.7**, Vuex 3.6, Vue Router 3.5, Element UI 2.15, Pinia (parallel migration), Options API only
  - Vue3 panel (`src/renderer-panel/`): **Vue 3 + Vite + TypeScript + Pinia + vue-i18n + Element Plus**, Composition API / `<script setup>`, built into `dist/electron/panel/`, wired to a dedicated `panelWindow` via `src/main/loader/panel.preload.js`
- Backend (internal): Fastify 4.9 server inside the renderer process — Socket.IO, logging, plugins; server auth via **better-auth + Drizzle** (`server/auth/`, tables `user`/`session`/`account`/`verification`)
- Realtime: Socket.IO (`/io`) + **Centrifugo push** (`service/centrifuge/` → shopee-order, team-chat)
- Data: Sequelize 6.37 + Drizzle ORM (parallel migration) + SQLite (default, via `sqlite3` + `better-sqlite3`) / PostgreSQL (optional, per-database), PouchDB (secondary)
- Platforms: Shopee, Lazada, TikTok Shop, Tiki
- Build: Webpack 5 (renderer/main) + Vite (panel), Babel, Electron Builder
- Workers: Bree task scheduler for background jobs (`src/renderer/worker/`)

## Critical Constraints — Do Not Change

```json
{ "electron": "18.3.6", "sqlite3": "^5.1.6" }
```

These versions are pinned for native module compatibility. Never upgrade them.

## Ignored Directories — DO NOT Search or Read

```
node_modules/          external/node_modules/
dist/                  build/                  pack/
.babel-cache/          .webpack-cache/         .cache/
.shop-manager/         .docker-cache/
static/bin/            static/audio/           static/img/
static/icons/          static/webadmin/
reports/               test/temp/              test/data/
*.db  *.sqlite  *.sqlite3
package-lock.json
```

## Key Paths

```
src/
├── alias.js                 module-alias registration (renderer process)
├── main/                    Electron main process
│   ├── boostrap/            bootstrap entry (sic — folder name is "boostrap")
│   ├── loader/              argv, env, validator, preload.js, panel.preload.js (Vue3 panel bridge)
│   └── src/                 app, window (main/loading/worker/panel windows), ipc, service, plugin, extension, startupShop + plugins/, store/, utils/, webview/
├── renderer/                Main app (Vue2) + Fastify server + business logic
│   ├── api/                 HTTP clients (autoshopee/, platformApi/, plugin/, queue/, service/, agent/)
│   ├── config/              Configs (3rd/, app/, env/ Joi-validated envConfig, platform/, service/, shop/)
│   ├── constant/            App-level constants (worker/ subdirectory)
│   ├── data/                Static data & rules
│   ├── database/            Sequelize engine (sequelize/, couchdb/, pouchdb/)
│   ├── infra/               Database adapter layer — infra/database/ (config, constants, table names, dialect, drizzle/)
│   ├── ipc/                 IPC bridge (app/, main/, renderer/, bus/, emitter/, socket/)
│   ├── lib/                 Utilities (use/, utils/, 3rd/, electron-api/, extend/, http/)
│   ├── mcp/                 Embedded MCP server (tools/*.tool.js, dispatcher, index)
│   ├── models/              Sequelize models (Shop/, Shopee/{Order,Product,...})
│   ├── modules/             Platform domain modules (shopee/, lazada/, tiktok/, tiki/, orderApi/, shop/)
│   ├── plugin/              cache/, cron/, crypt/, electron/, i18n/, kv/, logger/, notify/, perf/, setting/, shop/, store/, use/, validator/
│   ├── server/              Fastify server (app.js, api/, auth/ better-auth+Drizzle)
│   ├── service/             Services by capability (database/, webview/, chat/, centrifuge/, disk/, fetch/, file/, metric/, notify/, plugin/, preload/, queue/)
│   ├── shared/              Cross-renderer utilities
│   ├── test/                Vitest unit/e2e + custom runner
│   ├── types/               JSDoc @typedef definitions
│   ├── worker/              Background workers (bree/, global/, shop/)
│   └── vue/                 Vue2 app (components/, composables/, directives/, mixin/, pinia/, plugin/, router/, store/, styles/, views/)
└── renderer-panel/          Vue3 + Vite + TS panel (own package.json) → builds to dist/electron/panel/
    └── src/                 App.vue, main.ts, router/, pinia/, i18n/, components/, views/, bridge/ (IPC RPC to main)
```

## Path Aliases

Defined in `src/alias.js`, `jsconfig.json`, `.eslintrc.js`, `vitest.config.js`, `vitest.e2e.config.js` — ALL must stay in sync when added/changed:

```
@/          → src/renderer/
@main/      → src/main/
@modules/   → src/renderer/modules/
@vue/       → src/renderer/vue/
@shared/    → src/renderer/shared/
@plugin/    → src/renderer/plugin/
@ipc/       → src/renderer/ipc/
@constant/  → src/renderer/constant/
@infra/     → src/renderer/infra/
@test/      → test/                  (jsconfig only)
```

Always use alias imports; avoid long relative paths.

## Runbook Commands

### Development

```bash
npm run dev             # Full app with hot reload
npm run dev:mcp         # dev + MCP_DEBUG=1 → opens CDP debug port 9222 (electron-cdp)
npm run dev:main:run    # Main process only
npm run server:run      # Fastify server only
npm run job:run         # Job scheduler only
```

> `dev:mcp` grabs the webview debugger via CDP; don't run it while the webview interceptor needs the debugger.

### Testing

Three test layers coexist:

```bash
npm run test            # Vitest unit tests   → src/renderer/test/unit/**/*.test.js
npm run test:watch      # Vitest watch mode
npm run test:e2e        # Vitest E2E (long timeout, serial) → src/renderer/test/e2e/**/*.test.js
npm run test:e2e:watch  # Vitest E2E watch mode
npm run test:run        # Custom runner (webpack + nodemon) → src/renderer/test/run/**/*.test.js
```

- **Vitest unit** (`vitest.config.js`): `environment: 'node'`, `testTimeout: 15000`, parallel.
- **Vitest E2E** (`vitest.e2e.config.js`): `testTimeout: 600000`, `fileParallelism: false`, assets stubbed via custom plugin, setup file `src/renderer/test/e2e/setup.js`.
- **Custom runner**: Each test file `src/renderer/test/run/<name>.test.js` exports `runTestCase()`. Auto-discovered via `require.context`. Select via `TEST_CASE` env var (e.g. `TEST_CASE=all`, `TEST_CASE=kv-*`, `TEST_CASE=mcp,llm`). Runs selected cases in parallel via `Promise.all`.

### Quality

```bash
npm run lint            # ESLint check
npm run lint:fix        # ESLint auto-fix
npm run pretty          # Prettier write
npm run format          # pretty + lint:fix (run before commit)
```

### Build

```bash
npm run build:dist      # Webpack (renderer/main) + Vue3 panel build (no packaging)
npm run build:win       # Full Windows build
npm run build:mac       # Full macOS build
npm run build:dir       # Build unpacked (for local testing)
npm run build:analyze   # Bundle analysis report
```

`build:dist` = `webpack/build.js` + `npm run panel:build` (the Vue3 `src/renderer-panel/` is bundled into the app).
Do NOT run `npm run build:dist && electron-builder` directly — use `npm run build:win`.

### Vue3 Panel (`src/renderer-panel/`)

```bash
npm run panel:install     # install panel deps
npm run panel:dev         # Vite dev server for the panel
npm run panel:build       # build panel (also runs inside build:dist)
npm run panel:typecheck   # vue-tsc typecheck
```

### Utilities

```bash
npm run cache:clear     # Clear node_modules/.cache and dist
npm run kill            # Kill lingering Electron dev processes
```

## Coding Conventions

### Language

- **Code identifiers**: English only (variables, functions, classes)
- **Comments**: None — code must be self-documenting
- **JSDoc**: Type annotations only (`@param`, `@returns`) — no descriptions
- **Docs (.md files)**: Vietnamese for product/team documentation

### Formatting (Prettier enforced)

- No semicolons, single quotes, 2-space indentation, no trailing commas
- Line endings: LF
- JS max width: 100 chars; Vue max width: 120 chars (vueIndentScriptAndStyle: true)

### ESLint

Extends `eslint:recommended` + `airbnb-base` + `plugin:vue/recommended`.
Strictly enforced: `curly: [2, 'all']`, `comma-dangle: [2, 'never']`.
Most airbnb/vue rules are disabled (~80 rules off) — focus on what is enforced.

### Vue

- **Options API only** — no Composition API in `.vue` files (composables are allowed in `composables/`)
- Component order: `name` → `components` → `mixins` → `model` → `props` → `data` → `computed` → `watch` → `created` → `mounted` → `beforeDestroy` → `methods`
- Component names: PascalCase
- Avoid lifecycle hooks: `beforeCreate`, `updated`
- Use `$nextTick()` for DOM access after reactive updates

### Naming

| Type                  | Convention             | Example              |
| --------------------- | ---------------------- | -------------------- |
| Variables, functions  | camelCase              | `fetchOrders()`      |
| Classes, Components   | PascalCase             | `ShopeeOrderList`    |
| Constants, IPC events | UPPER_SNAKE_CASE       | `MAX_RETRY`          |
| IPC wrapper functions | `ipc*` prefix          | `ipcFeatureAction()` |
| Composables           | `use*` prefix          | `useDebounce()`      |
| Model exports         | `XxxModal` (singleton) | `TriggerModal`       |
| Vuex actions          | PascalCase             | `AddNewShop`         |
| Vuex getters          | `get*` prefix          | `getActiveShop`      |
| Fastify plugins       | `*PluginRegister`      | `orderPluginRegister` |
| Route controllers     | `controller*`          | `controllerSearch`   |
| Route schemas         | `*Schema`              | `searchSchema`       |
| i18n keys             | `FEATURE_ACTION_DETAIL`| `ORDER_FETCH_ERROR`  |

### File Naming by Role

Files must end with a role-based suffix:
`.router.js`, `.model.js`, `.service.js`, `.schema.js`, `.validate.js`, `.api.js`,
`.loader.js`, `.handler.js`, `.config.js`, `.store.js`, `.middleware.js`, `.plugin.js`,
`.drizzle.js`, `.repository.js`, `.constant.js`, `.ipc.js`, `.util.js`, `.job.js`,
`.data.js`, `.get.js`

| Suffix | Vai trò |
|---|---|
| `.constant.js` | Hằng số, enum, frozen object |
| `.ipc.js` | IPC handler đăng ký channel main/renderer |
| `.util.js` | Pure utility, không state |
| `.job.js` | Bree job entry / WorkerJobManager runner |
| `.data.js` | Static data (mapping, dictionary) |
| `.get.js` | Pure getter factory function |

Files KHÔNG đụng (giữ nguyên):

- `index.js` (folder auto-resolve)
- Webpack entry: `src/main/index.js`, `src/main/index.dev.js`
- File class PascalCase đơn lẻ: `Socket.js`, `Transport.js`
- `*.vue`, `composables/use*.js`

## Architecture — Database

Multiple databases split by platform/feature, each can independently use SQLite (default) or PostgreSQL:

```
all (main), shop, shopee, shopee-order, tiktok-order, lazada-order, temp, order-v2 (Drizzle)
```

Configured in `src/renderer/infra/database/` — key files: `adapter.js`, `config.js`, `constants.js`, `dialect.js`, `schema.js`, `table.js`, `drizzle/`.

**Dialect guard** — always check dialect before SQLite-specific SQL:

```javascript
if (this.SequelizeApi.getDialect() === SQLITE_DIALECT) { /* PRAGMA... */ }
// or in standalone code:
import { isSQLite, isPostgres } from '@/infra/database'
```

### SequelizeLoaderModel

```
SequelizeLoaderBase → Sync → Crud → Query → Optimize → Core → EventBridge → Ipc → Bus → SequelizeLoaderModel
```

Export from `@/database/sequelize/api`. Constructor: `(SequelizeLoader, sortDefault=null, renderHandler=renderDefault, isTrigger=false)`.

**Aliases**: `find = findId`, `findOne = findQuery`, `list = findMany`, `update = updateId`, `remove = removeId`, `updateMany = updateQuery`, `removeMany = removeQuery`

### Sequelize Model Pattern (3-file structure)

```javascript
// models/<Name>/<Name>.schema.js
import { DataTypes, databaseShopee, defineTableShopee } from '@/infra/database'
export default databaseShopee.define(defineTableShopee.name, { _id: { type: DataTypes.UUID, ... } }, options)

// models/<Name>/<Name>.model.js
import { SequelizeLoaderModel } from '@/database/sequelize/api'
export class XxxModel extends SequelizeLoaderModel { /* custom methods */ }

// models/<Name>/index.js
export const XxxModal = new XxxModel(Schema, [['createdAt', 'DESC']])
```

Primary key is always `_id` (UUID). Export is singleton named `XxxModal` (not "Model").
All models registered in `src/renderer/models/all.js`.

### Drizzle Model Pattern (parallel migration)

Models migrating to Drizzle add 2 extra files alongside existing Sequelize files:

```javascript
// models/<Name>/<Name>.drizzle.js
import { sqliteTable, text, integer } from 'drizzle-orm/sqlite-core'
export const xxxTable = sqliteTable('TableName', {
  _id: text('_id').primaryKey(),
  name: text('name').default(''),
  isActive: integer('isActive', { mode: 'boolean' }).default(false),
  detail: text('detail', { mode: 'json' }).$type().default({})
})

// models/<Name>/<Name>.repository.js
import { DrizzleBaseRepository } from '@/infra/database/drizzle/repository'
export class XxxRepository extends DrizzleBaseRepository {
  _renderRow(row) { return row }
}
export const XxxRepo = new XxxRepository(drizzleInstance, xxxTable)
```

**Drizzle ↔ Sequelize type mapping**:

| Sequelize | Drizzle |
|---|---|
| `DataTypes.UUID` | `text('_id').primaryKey()` |
| `DataTypes.STRING` | `text('col').default('')` |
| `DataTypes.INTEGER` | `integer('col').default(0)` |
| `DataTypes.BOOLEAN` | `integer('col', { mode: 'boolean' }).default(false)` |
| `DataTypes.BIGINT` | `integer('col').default(0)` |
| `DataTypes.JSON` | `text('col', { mode: 'json' }).$type().default({})` |
| `DataTypes.DATE` | `text('col')` |
| `DataTypes.TEXT` | `text('col').default('')` |
| `DataTypes.VIRTUAL` | Omit — handle in `_renderRow()` |

**Currently using Drizzle**: Shop (table `Shops`, db `shop`), ShopeeOrder (table `ShopeeOrderV1s`, db `order-v2`). Server auth also uses Drizzle (`server/auth/auth.drizzle.js` → `user`, `session`, `account`, `verification` — better-auth).

## Architecture — Fastify Server

Singleton `FastifyServer` in `src/renderer/server/`. Route registration in `server/api/routes/index.js`.

**Route pattern**:

```javascript
// modules/<platform>/router/<feature>/<feature>.router.js
export const xxxPluginRegister = async (fastify) => {
  fastify.post('/search', { schema: searchSchema, handler: controllerSearch })
}
```

**Response format**: `{ success: true, data: result }` or `reply.status(400).send({ success: false, message: 'Error' })`.

**Schema note**: Use `querystring` (not `query`) for GET params in Fastify schemas.

**Route prefixes**: `/setting`, `/file`, `/pdf-parse`, `/webview`, `/shop`, `/shopee`, `/tiktok`, `/lazada`, `/tiki`, `/order`, `/fileLog`, `/tunnel`, `/bree`, `/trace`

## Architecture — Platform Modules

Each platform module follows:

```
modules/<platform>/
├── api/          Platform API clients
├── config/       Platform-specific configs
├── router/       Fastify route handlers (<feature>/<feature>.router.js)
├── service/      Business logic (api.js aggregator/facade)
├── validator/    Validation schemas
├── domain/       Domain logic
├── worker/       Background job handlers
└── constant.js
```

Cross-platform order abstraction in `modules/orderApi/` with `BaseOrderModel`, `BaseOrderService`, platform-specific implementations.

## Architecture — MCP Server

Embedded MCP (Model Context Protocol) server in `src/renderer/mcp/`, boots alongside the Fastify server when `mcpEnabled === true` (default `false` — opt-in). Bound to `127.0.0.1` only, port auto-picked from `9081-9099`.

**Entry**: `createMcpServer()` / `stopMcpServer()` in `mcp/index.js`, called from `server/index.js > _startMcp()`.

**Endpoints**: `POST /mcp` (JSON-RPC 2.0), `GET /health` — both gated by `Authorization: Bearer ${mcpAuthToken}` (32-byte hex, auto-generated). Methods: `initialize`, `tools/list`, `tools/call`, `resources/list`, `ping`, `notifications/initialized`.

**Settings** (`plugin/setting/define/server.js`): `mcpEnabled` (bool), `mcpAuthToken` (string), `mcpPort` (int).

**Tool registry**: 20 tools across `mcp/tools/*.tool.js` — `shop` (4), `order` cross-platform (3), `shopeeOrder` (4), `shopeeProduct` (3), `shopeeChat` (3), `system` (3). Each tool: `{ name, description, inputSchema, route: { method, path }, mapInput? }`.

**Dispatcher** (`mcp/dispatcher.js`): tools forward via loopback `http://127.0.0.1:${serverPort}/api` with header `token: ${serverToken}` (UndiciClient, 30s timeout). Path params (`:param`) auto-resolved + `encodeURIComponent`. Args validated via AJV before dispatch.

**Adding a tool**: create `<group>.tool.js` exporting tool object → import in `mcp/tools/index.js` → ensure target Fastify route exists → write test in `test/unit/mcp/`. Duplicate `name` throws `MCP_TOOL_DUPLICATE_NAME`.

**Chat integration** (`service/chat/`): `assistantChat.service.js > runChatTurn()` runs LLM ↔ tool loop (max 5 iterations, 8 tool calls/turn) using `dispatchTool()` directly (in-process, bypasses HTTP). LLM client: `api/autoshopee/llm.js` (OpenAI SDK + AutoShopee key proxy with cache + 401/429 auto-refresh). Health check: `healthCheck.service.js > checkAllHealth()`.

Full reference: `docs/mcp/architecture.md`.

## Architecture — Key Patterns

**I18N**: THREE separate instances — Vue I18n (`{param}`), Renderer/Server i18next (`{{param}}`), Main Process i18next (`{{param}}`). Element UI locale is separate.

**Vue Setting** (`plugin/setting/`): Reactive localStorage refs via `@vueuse/core`. Call `getSettingXxx()` in Vue `data()` — never in `computed` or Vuex store. In service code, access via `.value`.

**Worker System**: Only `WorkerJobManager` (`worker/global/manager/`) is active. BreeTaskService exists but is NOT connected.

**Concurrency Utilities** (`lib/use/each.js`): `MapConcurrency`, `MapSeries`, `MapChunk`, `EachConcurrency`, `EachSeries`, `EachChunk` — all support `{ concurrency, delay, signal, stopOnError }`.

**Vuex Store**: Conditional module loading by window type. State uses `createState()` factory. Getters: `get*`. Mutations: `SET_*`, `UPDATE_*`, `RESET_*`.

**Pinia trên Vue 2.7 (reactivity caveat — BẮT BUỘC đọc khi viết store/component Pinia trong `src/renderer/vue/`)**:

- Pinia ở đây chạy **reactivity của Vue 2.7** (`Object.defineProperty` observer, qua `vue-demi` → `isVue2`), KHÔNG phải proxy của Vue 3. Đây là giới hạn của **Vue core**, không phải của Pinia → **nâng version Pinia/package KHÔNG sửa được**. Pinia hiện đã ở bản cuối hỗ trợ Vue 2.7 (`2.x`); Pinia 3 yêu cầu Vue 3, cài vào sẽ gãy. Chỉ có proxy-reactivity thật khi migrate cả app lên Vue 3.
- Vì là observer Vue 2, phải né bẫy mutate trong **action**:
  - KHÔNG gán theo index/thêm key mới: `this.items[i].x = v`, `this.items[i] = v`, `this.obj.newKey = v` → không reactive.
  - Sửa 1 phần tử: `this.items.splice(i, 1, { ...this.items[i], ...patch })`.
  - Thêm/bớt: thay nguyên reference — `this.items = this.items.concat(created)` / `this.items = this.items.filter(...)`.
  - Object lồng nhau: thay cả object — `this.config = { ...this.config, key: v }`.
- Trong **component (Options API)**: đọc store qua `computed` (`computed: { items() { return this.store.items } }`) hoặc `setup()`; **KHÔNG destructure** state ra biến thường (mất reactivity) — nếu cần tách thì `storeToRefs(store)`. Khởi tạo store ref trong `data()` (`store: useXxxStore()`).
- **`@vue/composition-api`** vẫn còn cài + import ở nhiều file là **thừa** trên Vue 2.7 (Composition API đã built-in trong `vue`) và là nguồn lệch reactivity instance tiềm ẩn. Khi đụng tới: import từ `'vue'`, không phải `'@vue/composition-api'`. Đừng đổ lỗi reactivity cho Pinia trước khi loại trừ chỗ này.

**Error logging pattern**:

```javascript
try {
  return await api.call()
} catch (error) {
  logger.error({ msg: 'DESCRIPTIVE_ERROR_CODE', shopName: this.shopName, error })
  return null
}
```

**Service class pattern**: Constructor with `dataShop` → `execute()` method → export class + default function wrapper. See `docs/architecture/MODULES_DOCUMENTATION.md`.

**Factory function pattern**: `getSellerApi(shopData)` → `new SellerService(payloadApi)`, `getShopApi(shopDoc)` → `{ SellerApi, shopDetail }`.

**API Rate Limiting**: `RateLimiter` + `ShopRateLimiterManager` (LRU). Shopee: 20/2 req/s, TikTok: 10/2 req/s. Retry with exponential backoff on 429.

## Safe Change Rules

- Do NOT edit: `dist/`, `node_modules/`, `.shop-manager/logs/`, generated files
- Do NOT refactor unrelated code while fixing a scoped task
- Do NOT split files when refactoring — keep related logic together in the same file
- Do NOT upgrade `electron` or `sqlite3` versions
- Keep platform-specific logic inside `modules/<platform>/`
- When adding a new API route: update validate schema + service/controller + router registration together
- **When changing app router** (add/remove/rename a route, path, name, layout, meta, or param in `src/renderer/vue/router/` Vue2 OR `src/renderer-panel/src/router/` Vue3): you MUST update `docs/architecture/APP_ROUTER.md` in the same change — keep its route tree + detail tables in sync with the actual routes
- When editing aliases: update ALL FIVE files together (`src/alias.js`, `jsconfig.json`, `.eslintrc.js`, `vitest.config.js`, `vitest.e2e.config.js`)
- When editing shop count keys: keep `src/renderer/vue/config/countByStatus.js` and `src/renderer/models/Shop/Shop.constant.js` (`SHOP_LIST_KEY_COUNT_SET`) in sync
- When adding Drizzle schema: keep in sync with corresponding Sequelize `.schema.js`
- **When adding/editing a model field (column) on an existing table**: the schema change alone does NOT alter the live DB — you MUST add a migration. Append a migration item to the current-month file in `src/renderer/service/database/migrate/list/` (`time-MM-YYYY.js`), using the idempotent `addColumnSafe` pattern (`queryInterface.addColumn`, swallow "already exists"/"duplicate"). After editing any `.schema.js`/`.drizzle.js` field, ALWAYS remind the user to add/run the migration (Setting → Migrate, or `migrateDatabaseRun`). Migration `id` must be unique + dated (`<table>_<change>_YYYYMMDD`); `date` = today.
- When writing database queries: guard SQLite-specific SQL with dialect check
- When adding a new database: update `DATABASE_NAME` in `constants.js`, create lazy database in `init/`, add checkbox option in `SettingTabDatabaseRemote.vue`
- **Vue 2.7 reactivity caveat (áp dụng CHO CẢ Pinia store state, Vuex state, và Vue `data()`)** — Pinia chạy trên reactivity của Vue 2.7 (Object.defineProperty), nên 3 phép gán sau KHÔNG trigger render dù logic/DB vẫn chạy (bug điển hình: toast báo thành công nhưng UI/switch không đổi):
  - Gán theo index mảng `this.arr[index] = value` → dùng `this.arr.splice(index, 1, value)`
  - Set `this.arr.length = n` → dùng `splice`
  - Thêm KEY MỚI vào object reactive `this.map[newKey] = value` → gán lại cả object `this.map = { ...this.map, [newKey]: value }` (hoặc `Vue.set`/`this.$set`). Sửa key ĐÃ TỒN TẠI (`obj.existingKey = value`) thì reactive bình thường.
  - An toàn: gán nguyên cả state key (`this.shops = [...]`, `this.map = {...}`), `.push`/`.splice`, sửa prop có sẵn. KHÔNG mutate store state trực tiếp từ component — thêm action trong store.

## Validation Checklist Before Finalizing

**Run the harness gate first** — it deterministically catches convention/sync violations ESLint misses:

```bash
npm run harness:check:changed   # default for agents — only git-changed files
npm run harness:check           # fast group on whole repo (all checks except test)
npm run harness:check:full      # fast group + vitest
node scripts/harness check --json   # machine output for CI/agent
```

Checks: `alias-sync`, `drizzle-sequelize-sync`, `file-naming`, `code-language`, `shop-count-keys`, `lint`, `test`. Also: `npm run harness:context -- "<task>"` (rules/docs/files/gates to read), `harness:scaffold -- <type> <Name>` (file/step checklist), `harness:verify -- <target>` (runtime-verify recipe via MCP SQLite / electron-cdp / local API). Docs: `docs/harness/README.md` + `USAGE.md`.

Then the manual checks:

- Run `npm run lint` after JS/Vue changes
- Run `npm run build:dist` after webpack-related changes
- Run `npm run test` for unit-test-touching changes; `npm run test:e2e` if E2E flow touched
- Check that alias imports are used (not long relative paths)
- Confirm no Vietnamese text in code identifiers or comments
- Confirm JSDoc has no descriptions (types only)

### Refactor Thresholds

| Metric | Threshold | Action |
|---|---|---|
| File size | > 300 lines | Extract service / split files |
| Function | > 50 lines | Break into smaller functions |
| Component | > 500 lines | Extract mixins / services |
| Store module | > 300 lines | Extract service layer |
| Cyclomatic complexity | > 10 | Simplify logic |

## MCP SQLite Databases

Claude Code has direct read/write access to all SQLite databases via MCP servers. Each server provides: `list_tables`, `describe_table`, `read_query`, `write_query`, `create_table`.

| MCP Server | Database | Tables |
|---|---|---|
| `sm-sqlite-main` | all (main) | Migrates, BatchHistories, FilterBookmarks, Extensions, Bots, Proxies, Settings, Tags, ShopeeTriggers |
| `sm-sqlite-shop` | shop | Shops, ShopAddresses |
| `sm-sqlite-shopee` | shopee | ShopeeOrderException, ShopeeOrderReturn, ShopeeOrderBucket, ShopeeProductModelsV1, ShopeeProductSellerV1s, ShopeeProductGroupV1s, ShopeeProductGroupMemberV1s, ShopeeImageVersions, ShippingConfigs, ShippingLogs, ShopeeChatLogs, ShopeeChatScripts, ShopeeConversations, ShopeeProductCloneV1s, ShopeeProductWartermarkV1s |
| `sm-sqlite-shopee-order` | shopee-order | ShopeeOrderData |
| `sm-sqlite-lazada-order` | lazada-order | LazadaOrderData |
| `sm-sqlite-tiktok-order` | tiktok-order | TiktokOrderData |
| `sm-sqlite-order-v2` | order-v2 | ShopeeOrderV1s (Drizzle) |

Use `read_query` for SELECT queries and `write_query` for INSERT/UPDATE/DELETE. Use `describe_table` to inspect column schemas before querying.

**Order source matters** (avoid querying the wrong DB → 0 rows → wrong conclusion):

| Order DB / table | Fetch source |
|---|---|
| `order-v2` / `ShopeeOrderV1s` (`sm-sqlite-order-v2`) | Shopee **Seller API** (browser-based, cookie+token) |
| `shopee-order` / `ShopeeOrderData` (`sm-sqlite-shopee-order`) | Shopee **Open/Partner API** (accessToken) |
| `lazada-order` / `LazadaOrderData`, `tiktok-order` / `TiktokOrderData` | Open/Partner API |

A shop running on Seller API stores orders in `order-v2`, **not** `shopee-order`.

## Reference Docs

**`docs/INDEX.md`** is the master table of contents for everything under `docs/` (~90 files grouped by topic). Read it first to locate a specific doc. High-value entry points:

- `docs/architecture/CODEBASE_MAP.md` — fast codebase map (entry points, layers, aliases); `MODULES_DOCUMENTATION.md` — module detail; `DATA_STORAGE_PATHS.md` — storage paths
- `docs/modal/schema.md` — model schemas; `docs/architecture/SEQUELIZE_MODEL_API.md` — model API; `SEQUELIZE_IPC.md` — DB IPC flow
- `docs/api/` — `SERVER_API.md` (HTTP), `SOCKET.md` (Socket.IO), `LLM_API.md` (LLM proxy), `platform-api/` (push: autoshopee, Centrifugo)
- `docs/mcp/architecture.md` — embedded MCP server
- `docs/plugin/` — `CRYPT.md`, `IPC_EMIT.md`, `KV_CACHE.md`, `BREE_TASK.md` (inactive)
- `docs/shopee/` — Shopee domain: `note/` (rate-limit + anti-bot SAP headers), `logic/` (order status / paused rules), `fetch/` (order/income fetch), `rules/`, `interceptor/` (webview tracker pipeline — see `ADD_ENDPOINT_RECIPE.md`)
- `.claude/rules/` — detailed pattern rules (drizzle-repository, fastify-route, vue-component, vuex-store, api-client-hierarchy, vue-setting, i18n, response-format, file-naming)
- `.claude/skills/shopmanager-*` — task-specific skill sheets (models, server, router, etc.)

### Webview Tracker (Shopee interceptor)

Add/extend a tracked endpoint via `modules/shopee/service/webviewTracker/`: `index.js` (dispatcher) · `route.js` (`SHOPEE_TRACKER_ROUTES` + `matchTrackerUrl`) · `{order,prepare,count}.js` (parser+handler co-located) · `shared.util.js` · `util.js` (barrel re-export). New endpoint = parser+handler in the domain file + append route in `route.js` + glob URL in `tracker/shopee.js`. Scaffold: `node scripts/harness scaffold tracker <Name>`. Queues: `queueCreateOrderByShopId` (create) / `queueRefetchOrderId` (update) / `ShopModal.updateTrackerOrder` (count). Full recipe: `docs/shopee/interceptor/ADD_ENDPOINT_RECIPE.md`.

## Provenance

Formalized by Open Design from candidate 7138ac5d-682e-4bf8-b4b2-8cbe1bef56d2.
