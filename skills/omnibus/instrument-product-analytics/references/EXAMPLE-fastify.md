# PostHog fastify Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/fastify

---

## README.md

# PostHog Fastify example

A small Fastify 5 API ("burrito app") that shows how to integrate PostHog with `posthog-node` in a server application.

## Features

- **Plugin**: one PostHog client per process (or `null` when unconfigured), decorated onto the app as `app.posthog`
- **Request context**: an `onRequest` hook runs each request inside `posthog.withContext`, so captures carry the visitor
- **Graceful shutdown**: an `onClose` hook flushes queued events when the app closes
- **User identification**: `POST /login` validates input and identifies the user with a stable UUID
- **Signed-out visitors**: a per-visit cookie UUID with the `process_person_profile: false` option
- **Event capture**: `POST /burrito` sends `burrito_considered`
- **Feature flags**: `GET /dashboard` evaluates `new-dashboard-feature` with safe fallback
- **Error tracking**: `setErrorHandler` captures 5xx errors (`GET /profile` throws one)

## Getting started

### 1. Install dependencies

```bash
pnpm install
```

### 2. Configure PostHog

```bash
cp .env.example .env
```

Set `POSTHOG_PROJECT_TOKEN` to your project token. Set `POSTHOG_HOST` to `https://eu.i.posthog.com` for an EU project. When the token is missing, `app.posthog` is `null`, a warning is logged once outside production, and the app still boots and handles requests cleanly.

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
├── server.ts            # Registers plugins and routes, closes the app on SIGINT/SIGTERM
├── routes.ts            # Routes: login, burrito, dashboard, profile
└── plugins/
    ├── auth.ts          # Cookies, in-memory users and sessions, request.user
    └── posthog.ts       # Client, request context hook, error handler, shutdown
```

## Key integration points

### Plugin with request context

```typescript
const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()
if (!token) {
  app.decorate('posthog', null)
  return
}

const posthog = new PostHog(token, {
  host: process.env.POSTHOG_HOST || 'https://us.i.posthog.com',
  enableExceptionAutocapture: true,
})

app.decorate('posthog', posthog)

// Keep this hook callback-based so done() inside withContext continues the request in that context.
app.addHook('onRequest', (request, reply, done) => {
  posthog.withContext({ distinctId, properties, options }, done, { fresh: true })
})
```

Register the auth plugin first so `request.user` is set before this hook reads it.

### Errors and shutdown

```typescript
app.setErrorHandler((error, request, reply) => {
  if (statusCode >= 500) {
    app.posthog?.captureException(error, { properties: { $response_status_code: statusCode } })
  }
  reply.code(statusCode).send({ error: 'Internal server error' })
})

app.addHook('onClose', async () => {
  await posthog.shutdown(3000)
})
```

### Capturing inside a request

```typescript
// The distinct id and request properties come from the context.
app.posthog?.capture({ event: 'burrito_considered', properties: { source: 'api' } })

const flags = await app.posthog?.evaluateFlags()
const newDashboard = flags?.isEnabled('new-dashboard-feature') ?? false
```

## Reverse proxy

This is a server-only app, so it does not need a reverse proxy. A proxy only helps browser code avoid ad blockers.

## Learn more

- [PostHog Fastify docs](https://posthog.com/docs/libraries/fastify)
- [PostHog Node.js SDK docs](https://posthog.com/docs/libraries/node)

---

## .env.example

```example
# PostHog configuration
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com

```

---

## src/plugins/auth.ts

```ts
import cookie from '@fastify/cookie'
import { randomUUID } from 'node:crypto'
import fp from 'fastify-plugin'

export interface User {
  id: string
  username: string
}

declare module 'fastify' {
  interface FastifyRequest {
    user?: User
  }
  interface FastifyInstance {
    auth: {
      login(username: string): { user: User; sessionId: string }
      logout(sessionId: string | undefined): void
    }
  }
}

// In-memory users and sessions stand in for a real database and session store.
export default fp(async (app) => {
  const users = new Map<string, User>()
  const sessions = new Map<string, User>()

  await app.register(cookie)

  app.decorate('auth', {
    login(username: string) {
      let user = users.get(username)
      if (!user) {
        user = { id: randomUUID(), username }
        users.set(username, user)
      }
      const sessionId = randomUUID()
      sessions.set(sessionId, user)
      return { user, sessionId }
    },
    logout(sessionId: string | undefined) {
      if (sessionId) sessions.delete(sessionId)
    },
  })

  // Populates request.user from the session cookie. PostHog's hook runs after this one.
  app.addHook('onRequest', (request, _reply, done) => {
    const sessionId = request.cookies.session
    request.user = sessionId ? sessions.get(sessionId) : undefined
    done()
  })
})

```

---

## src/plugins/posthog.ts

```ts
import { randomUUID } from 'node:crypto'
import fp from 'fastify-plugin'
import { PostHog } from 'posthog-node'

declare module 'fastify' {
  interface FastifyInstance {
    posthog: PostHog | null
  }
}

export default fp(async (app) => {
  // Fastify handles route errors itself, so exception autocapture never sees them.
  // Register this handler unconditionally so error responses stay consistent even
  // when PostHog is unconfigured.
  app.setErrorHandler((error: Error & { status?: number; statusCode?: number }, request, reply) => {
    const statusCode = error.status ?? error.statusCode ?? (reply.statusCode >= 400 ? reply.statusCode : 500)

    if (statusCode >= 500) {
      app.posthog?.captureException(error, {
        properties: {
          $response_status_code: statusCode,
          $request_path: request.routeOptions.url,
        },
      })
    }

    reply.code(statusCode).send({ error: statusCode >= 500 ? 'Internal server error' : error.message })
  })

  // Decorate null when POSTHOG_PROJECT_TOKEN is unset rather than passing an empty
  // string with disabled set to true, and skip request context and shutdown hooks.
  const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()

  if (!token) {
    if (process.env.NODE_ENV !== 'production') {
      app.log.warn(
        'POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    app.decorate('posthog', null)
    return
  }

  const posthog = new PostHog(token, {
    host: process.env.POSTHOG_HOST || 'https://us.i.posthog.com',
    enableExceptionAutocapture: true,
  })

  app.decorate('posthog', posthog)

  // Everything captured while handling a request carries the visitor's identity.
  // Keep this hook callback-based so calling done() inside withContext continues
  // the request in that context.
  app.addHook('onRequest', (request, reply, done) => {
    let distinctId = request.user?.id
    const properties: Record<string, unknown> = {
      $request_method: request.method,
      request_id: request.id,
    }
    let options: { process_person_profile?: boolean } = {}

    if (!distinctId) {
      // Signed-out visitors get a per-visit cookie UUID with person profile
      // creation disabled instead of sharing a literal anonymous string.
      distinctId = request.cookies.visit_id
      if (!distinctId) {
        distinctId = randomUUID()
        reply.setCookie('visit_id', distinctId, { httpOnly: true, sameSite: 'lax', path: '/' })
      }
      options = { process_person_profile: false }
    }

    posthog.withContext({ distinctId, properties, options }, done, { fresh: true })
  })

  // app.close() runs this and waits for buffered events to be sent.
  app.addHook('onClose', async () => {
    await posthog.shutdown(3000)
  })
})

```

---

## src/routes.ts

```ts
import type { FastifyPluginAsync } from 'fastify'

const routes: FastifyPluginAsync = async (app) => {
  app.get('/', async (request) => ({
    message: 'Burrito API. POST /login, POST /burrito, GET /dashboard, GET /profile',
    user: request.user ?? null,
  }))

  // User identification: identify on login with the app's stable user UUID.
  app.post<{ Body: { username?: string } }>(
    '/login',
    { config: { rateLimit: { max: 10, timeWindow: '1 minute' } } },
    async (request, reply) => {
      // Reject blank usernames before creating a session, identifying, or capturing
      // so missing identity never falls back to a placeholder user.
      const username = request.body?.username?.trim()
      if (!username) {
        return reply.code(400).send({ error: 'username is required' })
      }

      const { user, sessionId } = app.auth.login(username)
      reply.setCookie('session', sessionId, { httpOnly: true, sameSite: 'lax', path: '/' })

      app.posthog?.identify({
        distinctId: user.id,
        properties: { username: user.username },
      })
      app.posthog?.capture({
        distinctId: user.id,
        event: 'user_logged_in',
        properties: { login_method: 'username' },
      })

      return { user }
    },
  )

  app.post('/logout', async (request, reply) => {
    if (request.user) {
      app.posthog?.capture({
        distinctId: request.user.id,
        event: 'user_logged_out',
      })
    }
    app.auth.logout(request.cookies.session)
    return reply.clearCookie('session', { path: '/' }).code(204).send()
  })

  // Custom event. The distinct id comes from the request context.
  app.post('/burrito', async () => {
    app.posthog?.capture({ event: 'burrito_considered', properties: { source: 'api' } })

    return { considered: true }
  })

  // Feature flag.
  app.get('/dashboard', async () => {
    let newDashboard = false
    try {
      const flags = await app.posthog?.evaluateFlags()
      newDashboard = flags?.isEnabled('new-dashboard-feature') ?? false
    } catch (error) {
      app.log.warn({ err: error }, 'Feature flag evaluation failed')
    }

    return { newDashboard }
  })

  // Error tracking: the error handler in plugins/posthog.ts captures this.
  app.get('/profile', async () => {
    throw new Error('Profile lookup failed')
  })
}

export default routes

```

---

## src/server.ts

```ts
import Fastify from 'fastify'
import rateLimit from '@fastify/rate-limit'
import auth from './plugins/auth.js'
import posthog from './plugins/posthog.js'
import routes from './routes.js'

const app = Fastify({ logger: true })

// Order matters: auth sets request.user before PostHog reads it, and both
// register before the routes.
// Rate limits apply only to routes that opt in through their config, such as /login.
await app.register(rateLimit, { global: false })
await app.register(auth)
await app.register(posthog)
await app.register(routes)

// Closing the app runs the onClose hook, which flushes PostHog.
for (const signal of ['SIGINT', 'SIGTERM'] as const) {
  process.once(signal, () => {
    app.close().then(() => process.exit(0))
  })
}

await app.listen({ port: Number(process.env.PORT ?? 3000), host: '0.0.0.0' })

```

---

