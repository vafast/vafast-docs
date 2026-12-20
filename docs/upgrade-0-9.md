---
title: 从 Vafast 0.8 升级到 0.9
description: 了解 Node.js 和 Bun 原生适配器、Workers 部署、路由优先级、请求体限制和中间件兼容性。
---

# 从 0.8 升级到 0.9

先在测试环境升级核心，保留现有路由和中间件顺序。确认鉴权、日志、限流及 Webhook 的行为后，再分批更新已使用的中间件。

```bash
npm install vafast@^0.9.0
```

## 运行时入口

| 部署环境 | 入口 | 需要检查 |
|---|---|---|
| Node.js | `import { serve } from 'vafast'` | 使用 `node:http`，无需安装 Bun |
| Bun | 与 Node.js 相同 | 默认使用原生 `Bun.serve` |
| Cloudflare Workers | 从 `vafast/web` 导入路由，导出 `{ fetch: app.fetch }` | 端口和上传限制由平台管理 |
| Deno | 从 `vafast/web` 导入路由 | 本地用 `Deno.serve(app.fetch)` |

[快速开始](/quick-start) 和 [部署指南](/patterns/deploy) 提供完整示例。配置 `headersTimeout` 或 `keepAliveTimeout` 会选择 Node HTTP 适配器。Bun 下添加 `upgrade`、`connection` 等底层监听器会切换到 Node HTTP。依赖套接字或 WebSocket 升级的服务可以从启动时就使用 `vafast/node-server` 的 `serve`。

## 路由与校验

- 路径优先。假设只有 `GET /items/new` 和 `POST /items/:id`，发送 `POST /items/new` 会返回 405。静态路径匹配后不会再改用参数路由。部分原先误报 404 的请求会得到 405，自动 OPTIONS 预检可返回 204。
- 参数保留原始编码。`/items/a%20b` 的 `id` 是 `a%20b`。如果业务自行解码，请避免重复处理。
- 非空的损坏 JSON 返回 400，未通过 Schema 校验返回 422。查询参数类型转换需要在路由中显式启用 `schema.coerceQuery`。
- 路由注册后再修改原中间件数组不会改变已注册的处理链。如要更新鉴权策略，请重新注册对应路由。

## 上传与代理

`serve` 默认限制为 1 MiB。请求头声明的长度超限会提前返回 413，没有 Content-Length 时按实际读取的字节数限制。超时会取消 `req.signal`。处理上传时同时检查正常请求、声明超限和分块超限，确认超限请求没有触发写入。

直连保持 `trustProxy: false`。位于反向代理后时，请把信任范围限制到实际直连的代理，确保入口覆盖来自外部的转发头。可信来源优先读取 X-Forwarded-For 的第一项。IPv4 CIDR 前缀必须为 0 到 32，`0.0.0.0/0` 信任所有 IPv4 地址。见 [API 参考](/api#trustproxy)。

## 中间件升级检查

| 中间件 | 回归用例 |
|---|---|
| [权限](/middleware/permission) | 检查动态路径、尾斜杠和多应用隔离。使用稳定的权限标识 |
| [请求日志](/middleware/request-logger) | 配套升级支持 413 短路的版本，确认保留超限日志且不会继续鉴权 |
| [限流](/middleware/rate-limit) | 核对真实客户端地址与限流键。需要自定义策略时指定 `generator` |
| [Webhook](/middleware/webhook) | 给动态路由配置稳定的事件标识，并核对签名和重复触发情况 |

中间件与处理器的字段同名时，从 `ctx.locals` 读取中间件的值。处理器内读取路由元数据时可以使用 `getRouteRegistry(ctx.req)`，应用外部使用 `app.getApiSpec()` 获取指定实例的接口文档。
