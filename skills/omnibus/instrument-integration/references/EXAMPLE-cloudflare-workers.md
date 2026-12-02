# PostHog cloudflare-workers Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/cloudflare-workers

---

## README.md

# PostHog Cloudflare Workers example

A [Cloudflare Workers](https://developers.cloudflare.com/workers/) example showing PostHog product analytics, user identification, feature flags, and error tracking with `posthog-node`, using the Workers pattern for short-lived handlers.

## Features

- **Product analytics**: capture a custom event (`burrito_considered`) per request
- **User identification**: identify on login with a stable user UUID and person properties (`$set`), while signed-out visitors get a per-visit cookie UUID and personless events
- **Feature flags**: evaluate a flag with `evaluateFlags()` and fall back to off if PostHog is unreachable
- **Error tracking**: report handled and unhandled errors with `captureExceptionImmediate()`
- **Flush before the Worker ends**: events are sent with `ctx.waitUntil()` so they are not lost after the response

## Getting started

### 1. Install dependencies

```bash
pnpm install
```

To add the SDK to your own Worker:

```bash
pnpm add posthog-node
```

### 2. Configure environment variables

`wrangler.toml` declares `POSTHOG_HOST` under `[vars]` and leaves `POSTHOG_PROJECT_TOKEN` unset rather than defaulting it to an empty string. For local development, copy `.dev.vars.example` to `.dev.vars` and set `POSTHOG_PROJECT_TOKEN` to your project token:

```bash
cp .dev.vars.example .dev.vars
```

For a deployed Worker, store the token with `wrangler secret put POSTHOG_PROJECT_TOKEN`. Use `https://eu.i.posthog.com` as `POSTHOG_HOST` for EU Cloud.

A missing token never breaks the Worker. PostHog returns `null` so events are skipped, and a warning naming `POSTHOG_PROJECT_TOKEN` is logged once per isolate unless `ENVIRONMENT` is `production`.

### 3. Run the Worker

```bash
pnpm dev
```

Open [http://localhost:8787](http://localhost:8787). Check the build without deploying:

```bash
pnpm typecheck
pnpm build
```

## Project structure

```
cloudflare-workers/
├── wrangler.toml        # Worker config and non-secret vars
├── .dev.vars.example    # Local environment template
├── tsconfig.json
├── package.json
└── src/
    ├── posthog.ts       # Creates the per-request PostHog client from env bindings
    └── index.ts         # Routes: login, events, flags, error tracking
```

## Key integration points

### Client (src/posthog.ts)

Workers can stop right after the response is sent, so the client sends every event immediately instead of batching. Network timeouts are short and retries are off so PostHog never stalls a request. Return `null` when `POSTHOG_PROJECT_TOKEN` is unset instead of passing an empty key.

```ts
const token = env.POSTHOG_PROJECT_TOKEN?.trim()
if (!token) return null

return new PostHog(token, {
  host: env.POSTHOG_HOST || 'https://us.i.posthog.com',
  flushAt: 1,
  flushInterval: 0,
  requestTimeout: 2000,
  fetchRetryCount: 0,
  enableExceptionAutocapture: true,
})
```

### Sending events before the Worker ends (src/index.ts)

Start each send without awaiting it, then hand the promises and `shutdown()` to `ctx.waitUntil()`. The response is not delayed and the Worker stays alive until the events are sent.

```ts
track(posthog?.captureImmediate({ distinctId: visitor.id, event: 'burrito_considered' }))

ctx.waitUntil(
  Promise.all(pending).finally(() => posthog?.shutdown().catch(() => {}))
)
```

### User identification (src/index.ts)

Validate that the login input is non-empty before setting cookies or capturing. Map the account to your app's stable UUID as `distinctId` instead of raw email, and include `email` in `$set` only when non-empty.

```ts
if (!email) {
  return new Response('Email is required', { status: 400 })
}

const userId = await userIdForEmail(email)
track(
  posthog?.captureImmediate({
    distinctId: userId,
    event: 'user_logged_in',
    properties: {
      login_method: 'email',
      ...(email ? { $set: { email } } : {}),
    },
  })
)
```

### Signed-out visitors (src/index.ts)

Visitors without a `user_id` cookie get a random UUID in an `anon_id` cookie, reused for the visit instead of sharing a literal `anonymous` id. Their events set `process_person_profile` to `false` so PostHog creates no person profile.

```ts
const anonymousOptions = visitor.anonymous ? { process_person_profile: false } : {}
```

### Feature flags (src/index.ts)

Awaiting the flag is the one place the response waits on PostHog, so errors are caught and the flag falls back to off.

```ts
const flags = await posthog?.evaluateFlags(visitor.id)
const showNewFeature = flags?.isEnabled('new-dashboard-feature') ?? false
```

### Error tracking (src/index.ts)

```ts
track(
  posthog?.captureExceptionImmediate(error, {
    distinctId: visitor.id,
    options: anonymousOptions,
  })
)
```

## Reverse proxy

A Worker sends events from the server, so ad blockers do not affect it and it does not need a reverse proxy. If your Worker serves a browser app that uses `posthog-js`, see [Using Cloudflare as a reverse proxy](https://posthog.com/docs/advanced/proxy/cloudflare.md).

## Learn more

- [PostHog Cloudflare Workers docs](https://posthog.com/docs/libraries/cloudflare-workers.md)
- [PostHog Node.js SDK](https://posthog.com/docs/libraries/node.md)

---

## .dev.vars.example

```example
# Copy to .dev.vars for `wrangler dev`. Values here override [vars] in wrangler.toml.
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com

```

---

## src/index.ts

```ts
import { createPostHogClient, type Env } from './posthog'

interface Visitor {
  id: string
  anonymous: boolean
  setCookie?: string
}

const COOKIE_OPTIONS = 'Path=/; HttpOnly; Secure; SameSite=Lax'

function readCookie(request: Request, name: string): string | undefined {
  const cookies = request.headers.get('cookie') ?? ''
  return cookies
    .split(';')
    .map((part) => part.trim().split('='))
    .find(([key]) => key === name)?.[1]
}

// Derive a deterministic UUID for each email so the demo uses a stable primary
// key as distinctId instead of passing a raw email address.
async function userIdForEmail(email: string): Promise<string> {
  const bytes = new Uint8Array(
    await crypto.subtle.digest('SHA-256', new TextEncoder().encode(email.toLowerCase()))
  )
  bytes[6] = (bytes[6] & 0x0f) | 0x40
  bytes[8] = (bytes[8] & 0x3f) | 0x80
  const hex = Array.from(bytes.slice(0, 16), (b) => b.toString(16).padStart(2, '0')).join('')
  return `${hex.slice(0, 8)}-${hex.slice(8, 12)}-${hex.slice(12, 16)}-${hex.slice(16, 20)}-${hex.slice(20, 32)}`
}

// Signed-in users keep the app's stable user UUID in a cookie. Signed-out
// visitors get a per-visit cookie UUID rather than a shared anonymous string
// so unrelated visitors are never merged into one person.
function getVisitor(request: Request): Visitor {
  const userId = readCookie(request, 'user_id')?.trim()
  if (userId) return { id: decodeURIComponent(userId), anonymous: false }

  const anonId = readCookie(request, 'anon_id')?.trim()
  if (anonId) return { id: anonId, anonymous: true }

  const id = crypto.randomUUID()
  return { id, anonymous: true, setCookie: `anon_id=${id}; ${COOKIE_OPTIONS}` }
}

function escapeHtml(value: string): string {
  return value.replace(/[&<>"']/g, (char) => `&#${char.charCodeAt(0)};`)
}

function page(title: string, body: string, setCookies: string[] = []): Response {
  const headers = new Headers({ 'content-type': 'text/html; charset=utf-8' })
  for (const cookie of setCookies) headers.append('set-cookie', cookie)
  return new Response(
    `<!doctype html><title>${title}</title><h1>${title}</h1>${body}`,
    { headers }
  )
}

export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    const posthog = createPostHogClient(env)
    // Signed-out visitors use a per-visit cookie UUID with process_person_profile
    // set to false instead of a shared literal like anonymous.
    const visitor = getVisitor(request)
    const url = new URL(request.url)

    const anonymousOptions = visitor.anonymous ? { process_person_profile: false } : {}

    // Sends started during the request. They are awaited after the response
    // is returned, then the client is shut down.
    const pending: Promise<unknown>[] = []
    const track = (send: Promise<void> | undefined) => {
      if (send) pending.push(send.catch((error) => console.warn('PostHog send failed', error)))
    }

    let response: Response
    try {
      response = await route()
    } catch (error) {
      track(
        posthog?.captureExceptionImmediate(error, {
          distinctId: visitor.id,
          options: anonymousOptions,
        })
      )
      console.error('Unhandled error', error)
      response = new Response('Internal server error', { status: 500 })
    }

    ctx.waitUntil(
      Promise.all(pending).finally(() => posthog?.shutdown().catch(() => {}))
    )

    if (visitor.setCookie && request.method === 'GET') response.headers.append('set-cookie', visitor.setCookie)
    return response

    async function route(): Promise<Response> {
      if (request.method === 'POST' && url.pathname === '/login') {
        const form = await request.formData()
        const email = String(form.get('email') ?? '').trim()

        // Require a non-empty login field instead of falling back to a shared
        // placeholder user id, and skip cookies and capture when blank.
        if (!email) {
          return new Response('Email is required', { status: 400 })
        }

        const userId = await userIdForEmail(email)

        // Identify on login with a stable UUID as distinctId and person properties
        // in $set, including email only when non-empty.
        track(
          posthog?.captureImmediate({
            distinctId: userId,
            event: 'user_logged_in',
            properties: {
              login_method: 'email',
              ...(email ? { $set: { email } } : {}),
            },
          })
        )

        return new Response(null, {
          status: 303,
          headers: { location: '/', 'set-cookie': `user_id=${encodeURIComponent(userId)}; ${COOKIE_OPTIONS}` },
        })
      }

      if (request.method === 'POST' && url.pathname === '/logout') {
        if (!visitor.anonymous) {
          track(
            posthog?.captureImmediate({
              distinctId: visitor.id,
              event: 'user_logged_out',
            })
          )
        }

        return new Response(null, {
          status: 303,
          headers: { location: '/', 'set-cookie': `user_id=; ${COOKIE_OPTIONS}; Max-Age=0` },
        })
      }

      if (url.pathname === '/burrito') {
        const count = Number(readCookie(request, 'burrito_count') ?? 0) + 1

        track(
          posthog?.captureImmediate({
            distinctId: visitor.id,
            event: 'burrito_considered',
            properties: { total_considerations: count },
            options: anonymousOptions,
          })
        )

        return page(
          'Burrito considered',
          `<p>You have considered a burrito <strong>${count}</strong> time(s).</p><p><a href="/">Back home</a></p>`,
          [`burrito_count=${count}; ${COOKIE_OPTIONS}`]
        )
      }

      if (url.pathname === '/dashboard') {
        // Awaiting the flag blocks the response, which is needed to render the page.
        // A PostHog failure falls back to the flag being off.
        let showNewFeature = false
        try {
          const flags = await posthog?.evaluateFlags(visitor.id)
          showNewFeature = flags?.isEnabled('new-dashboard-feature') ?? false
        } catch (error) {
          console.warn('Feature flag evaluation failed', error)
        }

        return page(
          'Dashboard',
          showNewFeature
            ? '<p>You are seeing the <strong>new</strong> dashboard feature.</p>'
            : '<p>You are seeing the <strong>standard</strong> dashboard.</p>'
        )
      }

      if (url.pathname === '/profile') {
        // Report a handled failure without failing the response.
        try {
          throw new Error('Profile data is unavailable')
        } catch (error) {
          track(
            posthog?.captureExceptionImmediate(error, {
              distinctId: visitor.id,
              options: anonymousOptions,
            })
          )
        }

        return page('Profile', '<p>Profile data is unavailable. The error was reported.</p>')
      }

      if (url.pathname === '/') {
        const status = visitor.anonymous
          ? 'Not signed in, anonymous visitor'
          : `Signed in as <strong>${escapeHtml(visitor.id)}</strong>`
        const form = visitor.anonymous
          ? `<form method="POST" action="/login">
               <label>Email <input name="email" type="email" placeholder="fan@example.com" required></label>
               <button>Log in</button>
             </form>`
          : '<form method="POST" action="/logout"><button>Log out</button></form>'

        return page(
          'Burrito app',
          `<p>${status}</p>${form}
           <ul>
             <li><a href="/burrito">Consider a burrito</a> (event)</li>
             <li><a href="/dashboard">Dashboard</a> (feature flag)</li>
             <li><a href="/profile">Profile</a> (error tracking)</li>
           </ul>`
        )
      }

      return new Response('Not found', { status: 404 })
    }
  },
} satisfies ExportedHandler<Env>

```

---

## src/posthog.ts

```ts
import { PostHog } from 'posthog-node'

export interface Env {
  POSTHOG_PROJECT_TOKEN?: string
  POSTHOG_HOST?: string
  ENVIRONMENT?: string
}

let warnedMissingToken = false

// Create a new client per request. Workers can be frozen as soon as the
// response is sent, so the client sends every event immediately instead of
// batching, and the caller shuts it down inside ctx.waitUntil().
export function createPostHogClient(env: Env): PostHog | null {
  // Return null when the project token is unset rather than passing an empty or
  // placeholder key, so unconfigured environments stay uninitialized cleanly.
  const token = env.POSTHOG_PROJECT_TOKEN?.trim()
  if (!token) {
    if (env.ENVIRONMENT !== 'production' && !warnedMissingToken) {
      warnedMissingToken = true
      console.warn(
        'POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured'
      )
    }
    return null
  }

  return new PostHog(token, {
    host: env.POSTHOG_HOST || 'https://us.i.posthog.com',
    flushAt: 1,
    flushInterval: 0,
    requestTimeout: 2000,
    fetchRetryCount: 0,
    enableExceptionAutocapture: true,
  })
}

```

---

## wrangler.toml

```toml
name = "posthog-cloudflare-workers-example"
main = "src/index.ts"
compatibility_date = "2026-10-01"

[observability]
enabled = true

# Non-secret config. Local overrides go in .dev.vars (see .dev.vars.example).
# Leave POSTHOG_PROJECT_TOKEN out of [vars] instead of defaulting it to an empty
# string, set it in .dev.vars locally or with wrangler secret put POSTHOG_PROJECT_TOKEN.
# Set ENVIRONMENT to "production" in the deployed Worker to silence the
# missing-token warning.
[vars]
POSTHOG_HOST = "https://us.i.posthog.com"

```

---

