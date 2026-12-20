---
title: Upgrade Vafast from 0.8 to 0.9
description: Check runtime adapters, Workers deployments, routing, upload limits and middleware when moving to Vafast 0.9.
---

# Upgrade from 0.8 to 0.9

Upgrade the core in staging first. Keep your existing routes and middleware order, then update the middleware you use and check authorization, logging, rate limits and webhooks.

```bash
npm install vafast@^0.9.0
```

## Runtime entry points

| Environment | Entry point | What to check |
|---|---|---|
| Node.js | `import { serve } from 'vafast'` | Uses `node:http` without a Bun dependency |
| Bun | Same code as Node.js | Uses native `Bun.serve` by default |
| Cloudflare Workers | Import routes from `vafast/web` and export `{ fetch: app.fetch }` | The platform manages sockets and upload limits |
| Deno | Import routes from `vafast/web` | Use `Deno.serve(app.fetch)` locally |

See [Quick Start](/en/quick-start) and [Deployment](/en/patterns/deploy). Setting `headersTimeout` or `keepAliveTimeout` selects the Node HTTP adapter. Attaching low-level listeners such as `upgrade` or `connection` can switch Bun to Node HTTP. Services that depend on sockets or WebSocket upgrades can import `serve` from `vafast/node-server` at startup.

## Routing and validation

- The path takes precedence. With only `GET /items/new` and `POST /items/:id`, a request to `POST /items/new` returns 405. Some requests that previously returned 404 now return 405, and automatic OPTIONS preflight can return 204.
- Parameters retain their original encoding. For `/items/a%20b`, the ID is `a%20b`. Avoid decoding values twice.
- Malformed nonempty JSON returns 400. Schema validation failures return 422. Set `schema.coerceQuery` on a route to opt into query coercion.
- Routes keep a snapshot of their middleware array. Register the route again to change its authorization policy.

## Uploads and proxies

The default `serve` limit is 1 MiB. Excessive declared lengths trigger an early 413. If Content-Length is absent, the adapter counts bytes as the body is read. A timeout aborts `req.signal`. Test normal and oversized uploads with and without a declared length and check that rejected uploads cause no writes.

Keep `trustProxy: false` for direct connections. Allow only known proxy peers and make sure the public entry point overwrites untrusted forwarding headers. For a trusted peer, the first X-Forwarded-For address takes precedence. IPv4 CIDR prefixes must be between 0 and 32. The network `0.0.0.0/0` trusts every IPv4 address. See the [API reference](/en/api#trustproxy).

## Middleware checklist

| Middleware | Regression checks |
|---|---|
| [Permission](/en/middleware/permission) | Check dynamic paths, trailing slashes and application isolation. Use stable permission keys |
| [Request logger](/en/middleware/request-logger) | Pair the core with a logger that stops at 413. Verify the log entry and that downstream authentication did not run |
| [Rate limit](/en/middleware/rate-limit) | Verify the client IP and the limit key. Use `generator` for a custom policy |
| [Webhook](/en/middleware/webhook) | Set stable event keys for dynamic routes and verify signatures and event counts |

Use `ctx.locals` for middleware values that share a name with a handler field. Use `getRouteRegistry(ctx.req)` for request-specific route metadata and `app.getApiSpec()` for a particular server instance outside a handler.
