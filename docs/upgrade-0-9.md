---
title: 从 Vafast 0.8 升级到 0.9
description: 判断 0.8 项目是否需要修改代码，按已用中间件选择安装命令，验证权限、上传和限流，再分批上线。
---

# 从 0.8 升级到 0.9

**不用强制升级。已有 Node.js 或 Bun 服务一般只要更新依赖，路由、处理器和启动代码可以原样保留。** `^0.8.3` 和 `^0.8.5` 都不会自动升到 0.9。已经在用 0.9.0 的项目可以直接看[上线前检查](#check)。

如果服务对动态路由做权限检查、接收分块上传，或在一个进程里运行多个应用，建议优先升级。0.8 的部分请求可能漏掉已声明的权限检查，或在没有 `Content-Length` 时超过上传上限。**只更新中间件无法修复旧核心的路由查找问题。**

## 1. 选一条安装命令

在项目的 `package.json` 中查找 `vafast` 和 `@vafast/request-logger`。在测试分支操作，保留升级前的依赖文件和锁文件。根据是否使用请求日志中间件，选下面一种方式，切换到项目使用的包管理器后复制命令。

### 没用 `@vafast/request-logger`

::: code-group

```bash [npm]
npm install vafast@0.9.0
```

```bash [Bun]
bun add vafast@0.9.0
```

:::

### 用了 `@vafast/request-logger`

::: code-group

```bash [npm]
npm install vafast@0.9.0 @vafast/request-logger@0.6.0
```

```bash [Bun]
bun add vafast@0.9.0 @vafast/request-logger@0.6.0
```

:::

请求日志中间件可能比鉴权更早读取请求体。配套升级后，如果日志中间件读到超限请求，会记录 413 并停止执行后续鉴权和处理器。`@vafast/logger` 是另一个包，单独使用它时只升级核心。

## 2. 判断是否需要改代码

### 运行时入口

**如果当前服务这样启动，升级前后代码相同。** 不需要安装另一个运行时，也无需改成 `Bun.serve()`。

```ts
import { serve } from 'vafast'
import { app } from './app' // 项目里已有的 Server 实例

serve({ port: 3000, fetch: app.fetch })
```

Node.js 仍用 `node:http`。Bun 默认改用原生 `Bun.serve`。现有的 `Bun.serve({ fetch: app.fetch })` 也可以继续用，上传上限等监听配置由 Bun 管理。

**只有在 Bun 上依赖 Node HTTP 底层接口时**，例如需要在启动时绑定 WebSocket 的 `upgrade` 监听器，才建议显式指定适配器。只改导入，后面的调用不变。

```diff
- import { serve } from 'vafast'
+ import { serve } from 'vafast/node-server'
```

设置 `headersTimeout` 或 `keepAliveTimeout` 时框架会自动选择 Node HTTP。Bun 下新增 `upgrade`、`connection` 等监听器会切换适配器，显式导入可以避免切换端口监听的短暂窗口。

计划部署到 Cloudflare Workers 或 Deno 等 Web 运行时，可以使用 `vafast/web`。Workers 导出 `{ fetch: app.fetch }`，Deno 可用 `Deno.serve(app.fetch)`。详见[部署指南](/patterns/deploy)和[快速开始](/quick-start)。

### 上传与代理

- **允许超过 1 MiB 的请求**。`serve()` 的默认上限仍是 1 MiB。现在分块上传也按实际读取的字节数检查。如果已有 `bodyLimit` 足够大，无需调整。假设接口允许请求体最大为 10 MiB，可把启动行改成下面这样。表单上传还要计算表单字段和分隔符的大小。

  ```ts
  serve({ port: 3000, fetch: app.fetch, bodyLimit: 10 * 1024 * 1024 })
  ```

- **使用反向代理**。直连保持 `trustProxy: false`。配置为 `true` 会信任所有直连来源，需确保外部无法绕过代理，且代理会覆盖客户端传入的转发头。也可指定实际代理地址，例如只有 `10.0.0.5` 直连时用 `trustProxy: ['10.0.0.5']`。非法 IPv4 网段不再匹配，`0.0.0.0/0` 会信任全部 IPv4 来源。参见 [trustProxy 配置](/api#trustproxy)。
### 自定义中间件

注册后再向原数组追加鉴权中间件不会生效。请在注册前组装好数组，或更新后重新注册路由。如果传给 `next()` 的字段与处理器内置字段同名，从 `ctx.locals` 读取自定义值。

## 3. 只更新项目用到的中间件 {#middleware}

除第一步的请求日志外，其余包可以分批升级。下面列出与 0.9.0 一起验证过的版本。没有使用的包无需安装。

| 已使用的包 | 建议操作 |
|---|---|
| [@vafast/permission](/middleware/permission) | 升到 `0.2.0`。核对动态路径使用的权限名，例如 `permission: 'items.read'` |
| [@vafast/webhook](/middleware/webhook) | 升到 `0.2.0`。核对已有订阅的事件名，例如 `webhook: { eventKey: 'items.changed' }`。Node.js 需满足依赖要求 ≥ 20.19.0 |
| [@vafast/rate-limit](/middleware/rate-limit) | 核对代理配置后升到 `0.1.0`。默认限流键优先采用 `req.ip`，自定义 `generator` 可保留 |
| `@vafast/auth-middleware`、`@vafast/logger` | 普通 Node.js 和 Bun 服务可保留原版本。在缺少 Node 全局对象的环境，分别使用 `0.5.3` 和 `0.2.12` |
| `@vafast/cors`、`@vafast/request-id` | 本次无需升级 |

例如项目还用了权限和 Webhook，可以接着运行 `npm install @vafast/permission@0.2.0 @vafast/webhook@0.2.0`。使用 Bun 时把 `npm install` 换成 `bun add`。

## 4. 上线前检查 {#check}

先运行项目现有的类型检查和测试，再在测试环境按实际使用的功能验证。**即使代码一行没改，以下请求的结果也可能改变。**

| 测什么 | 预期结果 |
|---|---|
| 无权限账号访问受保护的 `/items/42` 和 `/items/42/` | 两次都被拒绝，有权限账号正常访问。如果原本能访问的账号被拒绝，先核对权限声明和授权数据 |
| 发送正常请求体，再分别用定长和分块方式发送超限请求体 | 正常请求成功，超限返回 413，没有业务写入。启用[请求日志](/middleware/request-logger)时检查超限日志及后续鉴权调用次数 |
| 经真实代理发送两个不同客户端的请求 | 日志中的 IP 正确，两个客户端不共用限流额度。可信代理同时提供两个不同的 IP 头时，优先使用 `X-Forwarded-For` 第一项 |
| 动态路由上的日志和 Webhook | `log: false` 的路由没有请求日志，订阅方按预期事件名收到事件，没有重复投递 |

### 路由与校验

- 仍然优先匹配完整路径。如果只有 `GET /items/new` 和 `POST /items/:id`，请求 `POST /items/new` 返回 405。部分复杂路径原先误报的 404 会变成 405，自动 OPTIONS 预检可返回 204。路径参数仍保留原始编码，`a%20b` 不会自动变成空格。
- 解析非空的损坏 JSON 时返回 400，Schema 校验失败仍返回 422。若客户端只处理 422，补上 400 的提示。查询参数类型转换仍需显式启用 `schema.coerceQuery`。
- 单进程运行多个应用时，处理器内用 `getRouteRegistry(ctx.req)` 读取当前请求的路由信息，请求外用 `app.getApiSpec()` 获取指定实例的文档。

通过后提交 `package.json` 和锁文件，先部署一个实例，观察 403、405、413、429 和 Webhook 投递量。出现异常时先回滚到上一版部署产物，或恢复升级前的代码和锁文件后执行 `npm ci` 或 `bun install --frozen-lockfile`，再重新部署。涉及权限异常时先限制受影响接口的访问。
