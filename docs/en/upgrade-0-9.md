---
title: Upgrade Vafast from 0.8 to 0.9
description: Choose the right upgrade command for your middleware, identify code changes, and test authorization, uploads and rate limits before rollout.
---

# Upgrade from 0.8 to 0.9

**Upgrading is optional. Most Node.js and Bun services can keep their routes, handlers and startup code.** Neither `^0.8.3` nor `^0.8.5` will update to 0.9 automatically. Already on 0.9.0? Skip to the [pre-deployment checks](#check).

Prioritize services that authorize dynamic routes, accept chunked uploads or run several apps in one process. In 0.8 some requests could miss a declared permission check, or exceed the body limit without a `Content-Length` header. Upgrading middleware alone cannot fix route lookup in the old core.

## 1. Choose one install command

Look for `vafast` and `@vafast/request-logger` in `package.json`. Work on a test branch and keep the original manifest and lockfile. Choose the section that applies to your project, then select your package manager and copy that command.

### Without `@vafast/request-logger`

::: code-group

```bash [npm]
npm install vafast@0.9.0
```

```bash [Bun]
bun add vafast@0.9.0
```

:::

### With `@vafast/request-logger`

::: code-group

```bash [npm]
npm install vafast@0.9.0 @vafast/request-logger@0.6.0
```

```bash [Bun]
bun add vafast@0.9.0 @vafast/request-logger@0.6.0
```

:::

The request logger may read the body before authentication. Upgrade both packages together so the logger records a 413 and stops before calling downstream authentication or handlers when it detects an oversized body. If you only use `@vafast/logger`, a separate package, upgrade only the core.

## 2. Decide whether to change code

### Runtime entry points

**Keep this startup code unchanged.** You can use the same import on Node.js and Bun. There is no need to install a second runtime or switch to `Bun.serve()`.

```ts
import { serve } from 'vafast'
import { app } from './app' // Your existing Server instance

serve({ port: 3000, fetch: app.fetch })
```

Node.js still uses `node:http`. Bun now uses native `Bun.serve` by default. If you already call `Bun.serve({ fetch: app.fetch })` directly, you can keep that code. Bun manages listener settings such as the upload limit in that case.

**If your Bun service depends on low-level Node HTTP APIs**, such as a WebSocket `upgrade` listener at startup, you can select the Node adapter explicitly. Only the import changes.

```diff
- import { serve } from 'vafast'
+ import { serve } from 'vafast/node-server'
```

Setting `headersTimeout` or `keepAliveTimeout` selects Node HTTP automatically. Adding `upgrade` or `connection` listeners on Bun switches adapters. The explicit import avoids the brief interval while the port changes hands.

You only need `vafast/web` if you plan to target a Web runtime such as Cloudflare Workers or Deno. Export `{ fetch: app.fetch }` on Workers or use `Deno.serve(app.fetch)` on Deno. See [Deployment](/en/patterns/deploy) and [Quick start](/en/quick-start).

### Uploads and proxies

- **Bodies over 1 MiB**. The default for `serve()` is still 1 MiB. The limit now applies to bytes read from chunked uploads too. Keep the current `bodyLimit` if it covers your needs. For a maximum total request body of 10 MiB, use the following startup line. Include multipart fields and boundaries in the total.

  ```ts
  serve({ port: 3000, fetch: app.fetch, bodyLimit: 10 * 1024 * 1024 })
  ```

- **Reverse proxies**. Keep `trustProxy: false` for direct connections. With `true`, every direct peer is trusted. Ensure the proxy cannot be bypassed and overwrites client-supplied forwarding headers. You can restrict trust to actual proxy addresses, for example `trustProxy: ['10.0.0.5']` if that is your only peer. Invalid IPv4 ranges no longer match. `0.0.0.0/0` trusts every IPv4 address. See [trustProxy](/en/api#trustproxy).
### Custom middleware

Appending authorization middleware to the original array after registration has no effect. Build the array before registration or register the route again. Read custom values passed to `next()` from `ctx.locals` when names collide with built-in handler fields.

## 3. Update only the middleware you use {#middleware}

After the request logger in step 1, you can update other middleware in stages. These versions were tested with 0.9.0. Skip any packages your service does not use.

| Installed package | Recommended action |
|---|---|
| [@vafast/permission](/en/middleware/permission) | Upgrade to `0.2.0`. Check permission names on dynamic routes, for example `permission: 'items.read'` |
| [@vafast/webhook](/en/middleware/webhook) | Upgrade to `0.2.0`. Check event names against existing subscriptions, for example `webhook: { eventKey: 'items.changed' }`. Its dependency requires Node.js ≥ 20.19.0 |
| [@vafast/rate-limit](/en/middleware/rate-limit) | Check proxy settings before upgrading to `0.1.0`. The default key now prefers `req.ip`. Keep custom `generator` functions |
| `@vafast/auth-middleware` and `@vafast/logger` | Existing versions can stay on Node.js and Bun. For environments without Node globals, use `0.5.3` and `0.2.12` respectively |
| `@vafast/cors` and `@vafast/request-id` | No update required |

For example, a service using both permissions and webhooks can now run `npm install @vafast/permission@0.2.0 @vafast/webhook@0.2.0`. For Bun, replace `npm install` with `bun add`.

## 4. Check before deploying {#check}

Run your project's type checks and tests, then exercise the features you use in staging. **These outcomes can change even if you did not edit any application code.**

| Test | Expected result |
|---|---|
| Access protected `/items/42` and `/items/42/` without permission | Both are denied. Authorized accounts retain access. Check declarations and grants if a previously allowed user is denied |
| Send a valid body and then oversized bodies with fixed length and chunked transfer | The valid request succeeds. Both oversized requests return 413 without writes. With the [request logger](/en/middleware/request-logger), check the 413 entry and downstream authentication call count |
| Send requests from two clients through the real proxy | Logs identify the correct IPs and clients have separate rate limits. If the trusted proxy sends conflicting IP headers, the first `X-Forwarded-For` entry takes precedence |
| Inspect logs and webhooks for dynamic routes | Routes with `log: false` produce no request logs. The subscriber receives the expected event without duplicates |

### Routing and validation

- Complete paths still take priority. With only `GET /items/new` and `POST /items/:id`, a request to `POST /items/new` returns 405. Some complex paths that incorrectly returned 404 now return 405, and automatic OPTIONS preflight can return 204. Parameters keep their original encoding, including `a%20b`.
- Parsing malformed nonempty JSON returns 400. Schema validation failures still return 422. Add a 400 error message if the client only handles 422. Query coercion requires explicit `schema.coerceQuery`.
- For multiple apps in one process, use `getRouteRegistry(ctx.req)` inside handlers and `app.getApiSpec()` outside a request to read the correct application's API documentation.

Commit `package.json` and the lockfile. Deploy one instance first and watch 403, 405, 413 and 429 responses and webhook delivery counts. To roll back, redeploy the previous artifact or restore the previous code and lockfile, run `npm ci` or `bun install --frozen-lockfile` and redeploy. Restrict access to affected endpoints first if authorization fails.
