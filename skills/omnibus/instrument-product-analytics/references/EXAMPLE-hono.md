# PostHog hono Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/hono

---

## README.md

# PostHog Hono example

A small Hono API ("burrito app") running on Node.js that shows how to integrate PostHog with `posthog-node` in a server application.

## Features

- **Middleware**: runs each request inside `posthog.withContext`, so captures carry the visitor
- **One client per process**: created once in `src/posthog.ts` (or `null` when unconfigured) and flushed on shutdown
- **User identification**: `POST /login` validates input and identifies the user with a stable UUID
- **Signed-out visitors**: a per-visit cookie UUID with the `process_person_profile: false` option
- **Event capture**: `POST /burrito` sends `burrito_considered`
- **Feature flags**: `GET /dashboard` evaluates `new-dashboard-feature` with safe fallback
- **Error tracking**: `app.onError` captures exceptions (`GET /profile` throws one)

## Getting started

### 1. Install dependencies

```bash
pnpm install
```

### 2. Configure PostHog

```bash
cp .env.example .env
```

Set `POSTHOG_PROJECT_TOKEN` to your project token. Set `POSTHOG_HOST` to `https://eu.i.posthog.com` for an EU project. When the token is missing, `posthog` is `null`, a warning is logged once outside production, and the app still boots and handles requests cleanly.

### 3. Run the app

```bash
pnpm dev
```

### 4. Try it out

```bash
curl -c jar -b jar -X POST localhost:3000/burrito
curl -c jar -b jar -X POST -H 'content-type: application/json' -d '{"username":"ada"}' localhost:3000/login
curl -c jar -b jar -X POST localhost:3000/burrito
curl -c jar -b jar localhost:3000/dashboard
curl -c jar -b jar localhost:3000/profile
```

## Project structure

```text
src/
├── index.ts       # Routes, error handler, server, and shutdown
├── auth.ts        # Cookie sessions and in-memory users
└── posthog.ts     # The PostHog client and the request context middleware
```

## Key integration points

### Client and middleware

```typescript
const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()

export const posthog: PostHog | null = token
  ? new PostHog(token, {
      host: process.env.POSTHOG_HOST || 'https://us.i.posthog.com',
      enableExceptionAutocapture: true,
    })
  : null

export const posthogMiddleware = createMiddleware(async (c, next) => {
  if (!posthog) return next()
  // distinctId is the signed-in user's id, or a per-visit UUID with the
  // process_person_profile: false option for signed-out visitors.
  return posthog.withContext({ distinctId, properties, options }, next, { fresh: true })
})
```

Register the auth middleware first so `user` is set before PostHog reads it. The server flushes the client once on shutdown with `await posthog?.shutdown(3000)`, so there is no flush per request.

### Capturing inside a request

```typescript
// The distinct id and request properties come from the context.
posthog?.capture({ event: 'burrito_considered', properties: { source: 'api' } })

const flags = await posthog?.evaluateFlags()
const newDashboard = flags?.isEnabled('new-dashboard-feature') ?? false
```

### Error tracking

```typescript
app.onError((err, c) => {
  posthog?.captureException(err, { properties: { $request_path: c.req.path } })
  return c.json({ error: 'Internal server error' }, 500)
})
```

## Reverse proxy

This is a server-only app, so it does not need a reverse proxy. A proxy only helps browser code avoid ad blockers.

## Learn more

- [PostHog Hono docs](https://posthog.com/docs/libraries/hono)
- [PostHog Node.js SDK docs](https://posthog.com/docs/libraries/node)

---

## .env.example

```example
# PostHog configuration
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com

```

---

## src/auth.ts

```ts
import type { Context } from 'hono'
import { deleteCookie, getCookie, setCookie } from 'hono/cookie'
import { createMiddleware } from 'hono/factory'
import { randomUUID } from 'node:crypto'

export interface User {
  id: string
  username: string
}

// In-memory users and sessions stand in for a real database and session store.
const users = new Map<string, User>()
const sessions = new Map<string, User>()

export const authMiddleware = createMiddleware<{ Variables: { user?: User } }>(async (c, next) => {
  const sessionId = getCookie(c, 'session')
  const user = sessionId ? sessions.get(sessionId) : undefined
  if (user) c.set('user', user)
  await next()
})

export function login(c: Context, username: string): User {
  let user = users.get(username)
  if (!user) {
    user = { id: randomUUID(), username }
    users.set(username, user)
  }
  const sessionId = randomUUID()
  sessions.set(sessionId, user)
  setCookie(c, 'session', sessionId, { httpOnly: true, sameSite: 'Lax', path: '/' })
  return user
}

export function logout(c: Context): void {
  const sessionId = getCookie(c, 'session')
  if (sessionId) sessions.delete(sessionId)
  deleteCookie(c, 'session', { path: '/' })
}

```

---

## src/index.ts

```ts
import { serve } from '@hono/node-server'
import { Hono } from 'hono'
import { authMiddleware, login, logout, type User } from './auth.js'
import { posthog, posthogMiddleware } from './posthog.js'

const app = new Hono<{ Variables: { user?: User } }>()

// Order matters: auth sets `user` before PostHog reads it.
app.use('*', authMiddleware)
app.use('*', posthogMiddleware)

app.get('/', (c) =>
  c.json({
    message: 'Burrito API. POST /login, POST /burrito, GET /dashboard, GET /profile',
    user: c.get('user') ?? null,
  }),
)

// User identification: identify on login with the app's stable user UUID.
app.post('/login', async (c) => {
  // Reject blank usernames before creating a session, identifying, or capturing
  // so missing identity never falls back to a placeholder user.
  const body = await c.req.json<{ username?: string }>().catch(() => ({}) as { username?: string })
  const username = body.username?.trim()
  if (!username) {
    return c.json({ error: 'username is required' }, 400)
  }

  const user = login(c, username)

  posthog?.identify({
    distinctId: user.id,
    properties: { username: user.username },
  })
  posthog?.capture({
    distinctId: user.id,
    event: 'user_logged_in',
    properties: { login_method: 'username' },
  })

  return c.json({ user })
})

app.post('/logout', (c) => {
  const user = c.get('user')
  if (user) {
    posthog?.capture({
      distinctId: user.id,
      event: 'user_logged_out',
    })
  }
  logout(c)
  return c.body(null, 204)
})

// Custom event. The distinct id comes from the request context.
app.post('/burrito', (c) => {
  posthog?.capture({ event: 'burrito_considered', properties: { source: 'api' } })

  return c.json({ considered: true })
})

// Feature flag.
app.get('/dashboard', async (c) => {
  let newDashboard = false
  try {
    const flags = await posthog?.evaluateFlags()
    newDashboard = flags?.isEnabled('new-dashboard-feature') ?? false
  } catch (error) {
    console.warn('Feature flag evaluation failed', error)
  }

  return c.json({ newDashboard })
})

// Error tracking: onError captures this.
app.get('/profile', () => {
  throw new Error('Profile lookup failed')
})

app.onError((err, c) => {
  posthog?.captureException(err, {
    properties: {
      $request_path: c.req.path,
      $request_method: c.req.method,
    },
  })

  return c.json({ error: 'Internal server error' }, 500)
})

const server = serve({ fetch: app.fetch, port: Number(process.env.PORT ?? 3000) }, (info) => {
  console.log(`Listening on http://localhost:${info.port}`)
})

// Stop accepting requests, then flush queued PostHog events.
for (const signal of ['SIGINT', 'SIGTERM'] as const) {
  process.once(signal, () => {
    server.close(async () => {
      await posthog?.shutdown(3000)
      process.exit(0)
    })
  })
}

```

---

## src/posthog.ts

```ts
import { getCookie, setCookie } from 'hono/cookie'
import { createMiddleware } from 'hono/factory'
import { randomUUID } from 'node:crypto'
import { PostHog } from 'posthog-node'
import type { User } from './auth.js'

// Leave posthog null when POSTHOG_PROJECT_TOKEN is unset rather than passing
// an empty string with disabled set to true.
const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()

if (!token && process.env.NODE_ENV !== 'production') {
  console.warn(
    'POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured',
  )
}

export const posthog: PostHog | null = token
  ? new PostHog(token, {
      host: process.env.POSTHOG_HOST || 'https://us.i.posthog.com',
      enableExceptionAutocapture: true,
    })
  : null

// Everything captured while handling a request carries the visitor's identity.
// Register this after the middleware that sets `user`.
export const posthogMiddleware = createMiddleware<{ Variables: { user?: User } }>(async (c, next) => {
  if (!posthog) return next()

  const user = c.get('user')
  let distinctId = user?.id
  const properties: Record<string, unknown> = {
    $request_method: c.req.method,
    $request_path: c.req.path,
  }
  let options: { process_person_profile?: boolean } = {}

  if (!distinctId) {
    // Signed-out visitors get a per-visit cookie UUID with person profile
    // creation disabled instead of sharing a literal anonymous string.
    distinctId = getCookie(c, 'visit_id')
    if (!distinctId) {
      distinctId = randomUUID()
      setCookie(c, 'visit_id', distinctId, { httpOnly: true, sameSite: 'Lax', path: '/' })
    }
    options = { process_person_profile: false }
  }

  return posthog.withContext({ distinctId, properties, options }, next, { fresh: true })
})

```

---

