# PostHog tanstack-start Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/tanstack-start

---

## README.md

# PostHog TanStack Start example

This is a [TanStack Start](https://tanstack.com/start) example demonstrating PostHog integration with product analytics, session replay, feature flags, and error tracking.

## Features

- **Product analytics**: Track user events and behaviors
- **Session replay**: Record and replay user sessions
- **Error tracking**: Capture and track errors automatically
- **User authentication**: Demo login system with PostHog user identification and session restore
- **Server-side & client-side tracking**: Complete examples of both tracking methods
- **Reverse proxy**: PostHog ingestion through a TanStack Start server route

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` in the root directory and set your project token:

```bash
VITE_PUBLIC_POSTHOG_PROJECT_TOKEN=
VITE_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings). Leave `VITE_PUBLIC_POSTHOG_PROJECT_TOKEN` blank until you have a real token. When the token is unset, the app still builds and runs, logs an error in browser development builds and a warning on the server outside production, and skips PostHog initialization.

### 3. Run the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the app.

## Project structure

```
src/
├── components/
│   └── Header.tsx           # Navigation header with auth state
├── contexts/
│   └── AuthContext.tsx      # Authentication context with PostHog integration
├── utils/
│   └── posthog-server.ts    # Server-side PostHog client
├── routes/
│   ├── __root.tsx           # Root route with PostHogProvider
│   ├── index.tsx            # Home/login page
│   ├── burrito.tsx          # Demo feature page with event tracking
│   ├── profile.tsx          # User profile with error tracking demo
│   ├── ingest.$.ts          # Reverse proxy to PostHog
│   └── api/
│       ├── auth/
│       │   └── login.ts     # Login API with server-side tracking
│       └── burrito/
│           └── consider.ts  # Burrito API with server-side tracking
└── styles.css               # Global styles

.env                         # Environment variables
```

## Key integration points

### Client-side initialization (`src/routes/__root.tsx`)

PostHog is initialized using `PostHogProvider` from `@posthog/react`. The provider wraps the app in the root shell component only when `VITE_PUBLIC_POSTHOG_PROJECT_TOKEN` is configured:

```tsx
import { PostHogProvider } from '@posthog/react'

{posthogToken ? (
  <PostHogProvider
    apiKey={posthogToken}
    options={{
      api_host: '/ingest',
      ui_host: import.meta.env.VITE_PUBLIC_POSTHOG_HOST?.includes('eu.')
        ? 'https://eu.posthog.com'
        : 'https://us.posthog.com',
      defaults: '2026-08-30',
      capture_exceptions: true,
      debug: import.meta.env.DEV,
      tracing_headers:
        typeof window !== 'undefined' ? [window.location.hostname] : [],
    }}
  >
    {app}
  </PostHogProvider>
) : (
  app
)}
```

Without a token, browser builds log an error in development (`typeof window !== 'undefined'`) and render the app without `PostHogProvider`.

### Server-side setup (`src/utils/posthog-server.ts`)

For server-side tracking, use the `posthog-node` SDK with a singleton pattern that returns `null` when unconfigured:

```typescript
import { PostHog } from 'posthog-node'

let posthogClient: PostHog | null = null
let hasWarnedMissingToken = false

export function getPostHogClient(): PostHog | null {
  const rawToken =
    process.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN ??
    import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN
  const token =
    typeof rawToken === 'string' && rawToken.trim()
      ? rawToken.trim()
      : undefined

  if (!token) {
    if (
      !import.meta.env.PROD &&
      process.env.NODE_ENV !== 'production' &&
      !hasWarnedMissingToken
    ) {
      hasWarnedMissingToken = true
      console.warn(
        'VITE_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once VITE_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return null
  }

  if (!posthogClient) {
    posthogClient = new PostHog(token, {
      host:
        process.env.VITE_PUBLIC_POSTHOG_HOST ||
        import.meta.env.VITE_PUBLIC_POSTHOG_HOST ||
        'https://us.i.posthog.com',
      flushAt: 1,
      flushInterval: 0,
      requestTimeout: 2000,
      fetchRetryCount: 0,
      enableExceptionAutocapture: true,
    })
  }
  return posthogClient
}
```

### Server-side capture (`src/routes/api/*`)

Server-side events include the client's `$session_id` so they appear in the same session in PostHog. The `tracing_headers` option on `PostHogProvider` adds the `X-POSTHOG-SESSION-ID` and `X-POSTHOG-DISTINCT-ID` headers to same-origin requests automatically, so the frontend fetch needs no manual PostHog headers:

```typescript
// Client: tracing_headers is configured once on the PostHogProvider
options={{
  api_host: '/ingest',
  // Guarded for SSR, where window is undefined.
  tracing_headers: typeof window !== 'undefined' ? [window.location.hostname] : [],
}}

// Frontend fetch, no manual PostHog headers needed
await fetch('/api/burrito/consider', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ userId: user.id, totalConsiderations: nextCount }),
})
```

```typescript
// Server: require userId, read session ID from header, and await flush safely
import { getPostHogClient } from '../../../utils/posthog-server'

const trimmedUserId = typeof userId === 'string' ? userId.trim() : ''
if (!trimmedUserId) {
  return json({ error: 'User id is required' }, { status: 400 })
}

const sessionId = request.headers.get('X-PostHog-Session-Id')
const posthog = getPostHogClient()

if (posthog && trimmedUserId) {
  posthog.capture({
    distinctId: trimmedUserId,
    event: 'burrito_considered',
    properties: {
      $session_id: sessionId || undefined,
      total_considerations: totalConsiderations,
      source: 'api',
    },
  })

  await posthog.flush().catch(() => {})
}
```

### Reverse proxy (`src/routes/ingest.$.ts`)

Ad blockers drop events sent to PostHog's domain. This example sends them through your own domain instead. A server route at `/ingest/$` forwards `/ingest/static/*` and `/ingest/array/*` to PostHog's assets host and every other `/ingest/*` request to PostHog's ingestion host. It sets the `host` header and removes cookies and non-PostHog credentials from the forwarded request. Because it is a server route, it works in development and in production builds.

```typescript
export const Route = createFileRoute('/ingest/$')({
  server: {
    handlers: {
      GET: proxyToPostHog,
      POST: proxyToPostHog,
    },
  },
})
```

The proxy follows the region in `VITE_PUBLIC_POSTHOG_HOST`: `https://us.i.posthog.com` or `https://eu.i.posthog.com`. It derives the ingestion host, the assets host (`-assets.i.posthog.com`), and `ui_host` (`https://us.posthog.com` or `https://eu.posthog.com`) from that one value, so an EU project only needs to set `VITE_PUBLIC_POSTHOG_HOST`. Pick a proxy path unique to your app rather than a common name such as `/analytics` or `/telemetry`. If you deploy somewhere that can't run server routes, use the [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy) instead.

### User identification (`src/contexts/AuthContext.tsx`)

Identify users with their stable user ID on login and when restoring a persisted session from `localStorage`, keeping `username` in person properties:

```typescript
import { usePostHog } from '@posthog/react'

const posthog = usePostHog()

posthog.identify(user.id, {
  username: user.username,
})
posthog.capture('user_logged_in', {
  login_method: 'username',
})
```

### Event tracking (`src/routes/burrito.tsx`)

Keep PII such as `username` out of event properties:

```typescript
import { usePostHog } from '@posthog/react'

const posthog = usePostHog()

posthog.capture('burrito_considered', {
  total_considerations: nextCount,
  source: 'client',
})
```

### Error tracking (`src/routes/profile.tsx`)

```typescript
posthog.captureException(error)
```

## Learn more

- [PostHog documentation](https://posthog.com/docs)
- [TanStack Start documentation](https://tanstack.com/start)
- [TanStack Router documentation](https://tanstack.com/router)
- [PostHog React integration](https://posthog.com/docs/libraries/react)
- [PostHog Node.js integration](https://posthog.com/docs/libraries/node)

---

## .env.example

```example
VITE_PUBLIC_POSTHOG_PROJECT_TOKEN=
VITE_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

```

---

## .prettierignore

```
package-lock.json
pnpm-lock.yaml
yarn.lock
```

---

## prettier.config.js

```js
//  @ts-check

/** @type {import('prettier').Config} */
const config = {
  semi: false,
  singleQuote: true,
  trailingComma: "all",
};

export default config;

```

---

## public/robots.txt

```txt
# https://www.robotstxt.org/robotstxt.html
User-agent: *
Disallow:

```

---

## src/components/Header.tsx

```tsx
import { Link } from '@tanstack/react-router'
import { useAuth } from '../contexts/AuthContext'

export default function Header() {
  const { user, logout } = useAuth()

  return (
    <header className="header">
      <div className="header-container">
        <nav>
          <Link to="/">Home</Link>
          {user && (
            <>
              <Link to="/burrito">Burrito Consideration</Link>
              <Link to="/profile">Profile</Link>
            </>
          )}
        </nav>
        <div className="user-section">
          {user ? (
            <>
              <span>Welcome, {user.username}!</span>
              <button onClick={logout} className="btn-logout">
                Logout
              </button>
            </>
          ) : (
            <span>Not logged in</span>
          )}
        </div>
      </div>
    </header>
  )
}

```

---

## src/contexts/AuthContext.tsx

```tsx
import {
  createContext,
  useContext,
  useEffect,
  useRef,
  useState,
} from 'react'
import { usePostHog } from '@posthog/react'
import type { ReactNode } from 'react'

interface User {
  id: string
  username: string
  burritoConsiderations: number
}

interface AuthContextType {
  user: User | null
  login: (username: string, password: string) => Promise<boolean>
  logout: () => void
  incrementBurritoConsiderations: () => void
}

const STORAGE_KEY = 'currentUser'
const AuthContext = createContext<AuthContextType | undefined>(undefined)
const users: Map<string, User> = new Map()
const isPostHogConfigured = Boolean(
  import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN?.trim(),
)

function readStoredUser(): User | null {
  if (typeof window === 'undefined') return null
  const raw = localStorage.getItem(STORAGE_KEY)
  if (!raw) return null

  try {
    const parsed = JSON.parse(raw) as Partial<User>
    if (
      typeof parsed.id === 'string' &&
      parsed.id.trim() &&
      typeof parsed.username === 'string' &&
      parsed.username.trim()
    ) {
      return {
        id: parsed.id,
        username: parsed.username,
        burritoConsiderations:
          typeof parsed.burritoConsiderations === 'number'
            ? parsed.burritoConsiderations
            : 0,
      }
    }
  } catch {
    // Remove legacy plain-string or malformed storage values cleanly.
  }

  localStorage.removeItem(STORAGE_KEY)
  return null
}

export function AuthProvider({ children }: { children: ReactNode }) {
  const posthog = usePostHog()
  const identifiedUserIdRef = useRef<string | null>(null)

  const [user, setUser] = useState<User | null>(() => {
    const stored = readStoredUser()
    if (stored) {
      users.set(stored.username, stored)
    }
    return stored
  })

  // Synchronize a restored localStorage session with PostHog on page reload using the stable user ID.
  useEffect(() => {
    if (!isPostHogConfigured || !user?.id) return
    if (identifiedUserIdRef.current === user.id) return
    identifiedUserIdRef.current = user.id
    posthog.identify(user.id, { username: user.username })
  }, [posthog, user])

  const login = async (
    username: string,
    password: string,
  ): Promise<boolean> => {
    const trimmedUsername = username.trim()
    // Reject blank credentials before calling the API, identify, or capture instead of falling back.
    if (!trimmedUsername || !password) {
      return false
    }

    try {
      // The session and distinct ID are added automatically by the
      // tracing_headers option configured on the PostHogProvider.
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ username: trimmedUsername, password }),
      })

      if (response.ok) {
        const { user: userData } = await response.json()
        if (!userData?.id) {
          return false
        }

        let localUser = users.get(trimmedUsername)
        if (!localUser) {
          localUser = userData as User
          users.set(trimmedUsername, localUser)
        }

        identifiedUserIdRef.current = localUser.id
        setUser(localUser)
        if (typeof window !== 'undefined') {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(localUser))
        }

        if (isPostHogConfigured) {
          // Identify with the stable user ID and keep username in person properties, never in capture event properties.
          posthog.identify(localUser.id, {
            username: trimmedUsername,
          })
          posthog.capture('user_logged_in', {
            login_method: 'username',
          })
        }

        return true
      }
      return false
    } catch (error) {
      console.error('Login error:', error)
      return false
    }
  }

  const logout = () => {
    // Only capture logout and reset PostHog when transitioning out of an authenticated session.
    if (!user) return

    if (isPostHogConfigured) {
      posthog.capture('user_logged_out')
      posthog.reset()
    }

    identifiedUserIdRef.current = null
    setUser(null)
    if (typeof window !== 'undefined') {
      localStorage.removeItem(STORAGE_KEY)
    }
  }

  const incrementBurritoConsiderations = () => {
    if (user) {
      const updatedUser: User = {
        ...user,
        burritoConsiderations: user.burritoConsiderations + 1,
      }
      users.set(updatedUser.username, updatedUser)
      setUser(updatedUser)
      if (typeof window !== 'undefined') {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(updatedUser))
      }
    }
  }

  return (
    <AuthContext.Provider
      value={{ user, login, logout, incrementBurritoConsiderations }}
    >
      {children}
    </AuthContext.Provider>
  )
}

export function useAuth() {
  const context = useContext(AuthContext)
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider')
  }
  return context
}

```

---

## src/router.tsx

```tsx
import { createRouter } from '@tanstack/react-router'

// Import the generated route tree
import { routeTree } from './routeTree.gen'

// Create a new router instance
export const getRouter = () => {
  return createRouter({
    routeTree,
    scrollRestoration: true,
    defaultPreloadStaleTime: 0,
  })
}

```

---

## src/routes/__root.tsx

```tsx
import { HeadContent, Scripts, createRootRoute } from '@tanstack/react-router'
import { TanStackRouterDevtoolsPanel } from '@tanstack/react-router-devtools'
import { TanStackDevtools } from '@tanstack/react-devtools'
import { PostHogProvider } from '@posthog/react'

import Header from '../components/Header'
import { AuthProvider } from '../contexts/AuthContext'

import appCss from '../styles.css?url'

export const Route = createRootRoute({
  head: () => ({
    meta: [
      {
        charSet: 'utf-8',
      },
      {
        name: 'viewport',
        content: 'width=device-width, initial-scale=1',
      },
      {
        title: 'TanStack Start Starter',
      },
    ],
    links: [
      {
        rel: 'stylesheet',
        href: appCss,
      },
    ],
  }),

  shellComponent: RootDocument,
})

const rawPosthogToken = import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN
const posthogToken =
  typeof rawPosthogToken === 'string' && rawPosthogToken.trim()
    ? rawPosthogToken.trim()
    : undefined

// Only emit the browser console error on the client in development when the token is unconfigured.
if (typeof window !== 'undefined' && !posthogToken && import.meta.env.DEV) {
  console.error(
    'VITE_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once VITE_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
  )
}

function RootDocument({ children }: { children: React.ReactNode }) {
  const app = (
    <AuthProvider>
      <Header />
      {children}
      <TanStackDevtools
        config={{
          position: 'bottom-right',
        }}
        plugins={[
          {
            name: 'Tanstack Router',
            render: <TanStackRouterDevtoolsPanel />,
          },
        ]}
      />
    </AuthProvider>
  )

  return (
    <html lang="en">
      <head>
        <HeadContent />
      </head>
      <body>
        {/* Skip PostHogProvider when the project token is missing instead of passing an empty or placeholder apiKey. */}
        {posthogToken ? (
          <PostHogProvider
            apiKey={posthogToken}
            options={{
              api_host: '/ingest',
              ui_host: import.meta.env.VITE_PUBLIC_POSTHOG_HOST?.includes('eu.')
                ? 'https://eu.posthog.com'
                : 'https://us.posthog.com',
              defaults: '2026-08-30',
              capture_exceptions: true,
              debug: import.meta.env.DEV,
              // Automatically add X-POSTHOG-SESSION-ID and X-POSTHOG-DISTINCT-ID
              // headers to same-origin requests so server-side events join the
              // same session. Guarded for SSR, where window is undefined.
              tracing_headers:
                typeof window !== 'undefined' ? [window.location.hostname] : [],
            }}
          >
            {app}
          </PostHogProvider>
        ) : (
          app
        )}
        <Scripts />
      </body>
    </html>
  )
}

```

---

## src/routes/api/auth/login.ts

```ts
import { createFileRoute } from '@tanstack/react-router'
import { json } from '@tanstack/react-start'
import { getPostHogClient } from '../../../utils/posthog-server'

const users = new Map<
  string,
  { id: string; username: string; burritoConsiderations: number }
>()

export const Route = createFileRoute('/api/auth/login')({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const body = await request.json()
        const { username, password } = body || {}
        const trimmedUsername =
          typeof username === 'string' ? username.trim() : ''

        // Reject missing credentials early so login never creates or tracks a blank user identity.
        if (!trimmedUsername || !password) {
          return json(
            { error: 'Username and password required' },
            { status: 400 },
          )
        }

        const isNewUser = !users.has(trimmedUsername)

        let user = users.get(trimmedUsername)
        if (!user) {
          user = {
            id: crypto.randomUUID(),
            username: trimmedUsername,
            burritoConsiderations: 0,
          }
          users.set(trimmedUsername, user)
        }

        const sessionId = request.headers.get('X-PostHog-Session-Id')
        const posthog = getPostHogClient()

        // Only capture when PostHog is configured and a stable user ID exists, keeping PII out of event properties.
        if (posthog && user.id) {
          posthog.capture({
            distinctId: user.id,
            event: 'server_login',
            properties: {
              $session_id: sessionId || undefined,
              isNewUser,
              source: 'api',
            },
          })

          // Flush queued events in this short-lived handler and ignore delivery errors so login still succeeds.
          await posthog.flush().catch(() => {})
        }

        return json({ success: true, user })
      },
    },
  },
})

```

---

## src/routes/api/burrito/consider.ts

```ts
import { createFileRoute } from '@tanstack/react-router'
import { json } from '@tanstack/react-start'
import { getPostHogClient } from '../../../utils/posthog-server'

export const Route = createFileRoute('/api/burrito/consider')({
  server: {
    handlers: {
      POST: async ({ request }) => {
        const body = await request.json()
        const { userId, totalConsiderations } = body || {}
        const trimmedUserId = typeof userId === 'string' ? userId.trim() : ''

        // Require an authenticated user ID and skip capture when missing rather than falling back to a placeholder ID.
        if (!trimmedUserId) {
          return json({ error: 'User id is required' }, { status: 400 })
        }

        const sessionId = request.headers.get('X-PostHog-Session-Id')
        const posthog = getPostHogClient()

        // Only capture when PostHog is configured and a valid user ID is present, without PII in event properties.
        if (posthog && trimmedUserId) {
          posthog.capture({
            distinctId: trimmedUserId,
            event: 'burrito_considered',
            properties: {
              $session_id: sessionId || undefined,
              total_considerations: totalConsiderations,
              source: 'api',
            },
          })

          // Flush queued events in this short-lived handler and ignore delivery errors so the request never stalls or fails.
          await posthog.flush().catch(() => {})
        }

        return json({ success: true })
      },
    },
  },
})

```

---

## src/routes/burrito.tsx

```tsx
import { createFileRoute, useNavigate } from '@tanstack/react-router'
import { useState } from 'react'
import { usePostHog } from '@posthog/react'
import { useAuth } from '../contexts/AuthContext'

const isPostHogConfigured = Boolean(
  import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN?.trim(),
)

export const Route = createFileRoute('/burrito')({
  component: BurritoPage,
  head: () => ({
    meta: [
      {
        title: 'Burrito Consideration - Burrito Consideration App',
      },
      {
        name: 'description',
        content: 'Consider the potential of burritos',
      },
    ],
  }),
})

function BurritoPage() {
  const { user, incrementBurritoConsiderations } = useAuth()
  const navigate = useNavigate()
  const posthog = usePostHog()
  const [hasConsidered, setHasConsidered] = useState(false)

  // Redirect to home if not logged in
  if (!user) {
    navigate({ to: '/' })
    return null
  }

  const handleClientConsideration = () => {
    const nextCount = user.burritoConsiderations + 1
    incrementBurritoConsiderations()
    setHasConsidered(true)
    setTimeout(() => setHasConsidered(false), 2000)

    // Capture client event without PII such as username in event properties.
    if (isPostHogConfigured) {
      posthog.capture('burrito_considered', {
        total_considerations: nextCount,
        source: 'client',
      })
    }
  }

  const handleServerConsideration = async () => {
    const nextCount = user.burritoConsiderations + 1
    incrementBurritoConsiderations()
    setHasConsidered(true)
    setTimeout(() => setHasConsidered(false), 2000)

    // The session and distinct ID are added automatically by the
    // tracing_headers option configured on the PostHogProvider.
    await fetch('/api/burrito/consider', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        userId: user.id,
        totalConsiderations: nextCount,
      }),
    })
  }

  return (
    <main>
      <div className="container">
        <h1>Burrito consideration zone</h1>
        <p>Take a moment to truly consider the potential of burritos.</p>

        <div
          style={{
            display: 'flex',
            flexDirection: 'column',
            alignItems: 'center',
            gap: '0.125rem',
          }}
        >
          <button
            onClick={handleClientConsideration}
            className="btn-burrito"
            style={{ backgroundColor: '#e07c24', color: '#fff' }}
          >
            Consider burrito (client)
          </button>
          <button
            onClick={handleServerConsideration}
            className="btn-burrito"
            style={{ backgroundColor: '#4a90d9', color: '#fff' }}
          >
            Consider burrito (server)
          </button>

          {hasConsidered && (
            <p className="success">
              Thank you for your consideration! Count:{' '}
              {user.burritoConsiderations}
            </p>
          )}
        </div>

        <div className="stats">
          <h3>Consideration stats</h3>
          <p>Total considerations: {user.burritoConsiderations}</p>
        </div>
      </div>
    </main>
  )
}

```

---

## src/routes/index.tsx

```tsx
import { createFileRoute } from '@tanstack/react-router'
import { useState } from 'react'
import { useAuth } from '../contexts/AuthContext'

export const Route = createFileRoute('/')({
  component: Home,
  head: () => ({
    meta: [
      {
        title: 'Burrito Consideration App',
      },
      {
        name: 'description',
        content: 'Consider the potential of burritos',
      },
    ],
  }),
})

function Home() {
  const { user, login } = useAuth()
  const [username, setUsername] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState('')

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setError('')

    try {
      const success = await login(username, password)
      if (success) {
        setUsername('')
        setPassword('')
      } else {
        setError('Please provide both username and password')
      }
    } catch (err) {
      console.error('Login failed:', err)
      setError('An error occurred during login')
    }
  }

  return (
    <main>
      {user ? (
        <div className="container">
          <h1>Welcome back, {user.username}!</h1>
          <p>You are logged in. Feel free to explore:</p>
          <ul>
            <li>Consider the potential of burritos</li>
            <li>View your profile and statistics</li>
          </ul>
        </div>
      ) : (
        <div className="container">
          <h1>Welcome to Burrito Consideration App</h1>
          <p>Please sign in to begin your burrito journey</p>

          <form onSubmit={handleSubmit} className="form">
            <div className="form-group">
              <label htmlFor="username">Username:</label>
              <input
                type="text"
                id="username"
                value={username}
                onChange={(e) => setUsername(e.target.value)}
                placeholder="Enter any username"
              />
            </div>

            <div className="form-group">
              <label htmlFor="password">Password:</label>
              <input
                type="password"
                id="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                placeholder="Enter any password"
              />
            </div>

            {error && <p className="error">{error}</p>}

            <button type="submit" className="btn-primary">
              Sign In
            </button>
          </form>

          <p className="note">
            Note: This is a demo app. Use any username and password to sign in.
          </p>
        </div>
      )}
    </main>
  )
}

```

---

## src/routes/ingest.$.ts

```ts
import { createFileRoute } from '@tanstack/react-router'

// Proxy to the region in VITE_PUBLIC_POSTHOG_HOST: us.i.posthog.com or eu.i.posthog.com
const API_HOST = new URL(
  process.env.VITE_PUBLIC_POSTHOG_HOST ||
    import.meta.env.VITE_PUBLIC_POSTHOG_HOST ||
    'https://us.i.posthog.com',
).hostname
const ASSET_HOST = API_HOST.replace('.i.posthog.com', '-assets.i.posthog.com')

async function proxyToPostHog({ request }: { request: Request }) {
  const url = new URL(request.url)
  const pathname = url.pathname.replace(/^\/ingest/, '')
  const hostname =
    pathname.startsWith('/static/') || pathname.startsWith('/array/')
      ? ASSET_HOST
      : API_HOST

  url.protocol = 'https:'
  url.hostname = hostname
  url.port = '443'
  url.pathname = pathname

  const headers = new Headers(request.headers)
  headers.set('host', hostname)
  // Remove cookies before forwarding to PostHog
  headers.delete('cookie')
  // Forward PostHog keys (Bearer phc_, phs_ or phx_), which the SDKs need. Strip any other credentials.
  if (!/^Bearer ph[csx]_/.test(headers.get('authorization') ?? '')) {
    headers.delete('authorization')
  }
  headers.set('accept-encoding', '')

  return fetch(url, {
    method: request.method,
    headers,
    body: request.body,
    // @ts-expect-error - duplex is required for streaming request bodies
    duplex: 'half',
  })
}

export const Route = createFileRoute('/ingest/$')({
  server: {
    handlers: {
      GET: proxyToPostHog,
      POST: proxyToPostHog,
    },
  },
})

```

---

## src/routes/profile.tsx

```tsx
import { createFileRoute, useNavigate } from '@tanstack/react-router'
import { usePostHog } from '@posthog/react'
import { useAuth } from '../contexts/AuthContext'

export const Route = createFileRoute('/profile')({
  component: ProfilePage,
  head: () => ({
    meta: [
      {
        title: 'Profile - Burrito Consideration App',
      },
      {
        name: 'description',
        content: 'Your burrito consideration profile',
      },
    ],
  }),
})

function ProfilePage() {
  const { user } = useAuth()
  const navigate = useNavigate()
  const posthog = usePostHog()

  // Redirect to home if not logged in
  if (!user) {
    navigate({ to: '/' })
    return null
  }

  const triggerTestError = () => {
    try {
      throw new Error('Test error for PostHog error tracking')
    } catch (err) {
      if (import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
        posthog.captureException(err)
      }
      console.error('Captured error:', err)
      alert('Error captured and sent to PostHog!')
    }
  }

  return (
    <main>
      <div className="container">
        <h1>User Profile</h1>

        <div className="stats">
          <h2>Your Information</h2>
          <p>
            <strong>Username:</strong> {user.username}
          </p>
          <p>
            <strong>Burrito Considerations:</strong>{' '}
            {user.burritoConsiderations}
          </p>
        </div>

        <div style={{ marginTop: '2rem' }}>
          <button
            onClick={triggerTestError}
            className="btn-primary"
            style={{ backgroundColor: '#dc3545' }}
          >
            Trigger Test Error (for PostHog)
          </button>
        </div>

        <div style={{ marginTop: '2rem' }}>
          <h3>Your Burrito Journey</h3>
          {user.burritoConsiderations === 0 ? (
            <p>
              You haven't considered any burritos yet. Visit the Burrito
              Consideration page to start!
            </p>
          ) : user.burritoConsiderations === 1 ? (
            <p>You've considered the burrito potential once. Keep going!</p>
          ) : user.burritoConsiderations < 5 ? (
            <p>You're getting the hang of burrito consideration!</p>
          ) : user.burritoConsiderations < 10 ? (
            <p>You're becoming a burrito consideration expert!</p>
          ) : (
            <p>You are a true burrito consideration master! 🌯</p>
          )}
        </div>
      </div>
    </main>
  )
}

```

---

## src/routeTree.gen.ts

```ts
/* eslint-disable */

// @ts-nocheck

// noinspection JSUnusedGlobalSymbols

// This file was automatically generated by TanStack Router.
// You should NOT make any changes in this file as it will be overwritten.
// Additionally, you should also exclude this file from your linter and/or formatter to prevent it from being checked or modified.

import { Route as rootRouteImport } from './routes/__root'
import { Route as ProfileRouteImport } from './routes/profile'
import { Route as BurritoRouteImport } from './routes/burrito'
import { Route as IndexRouteImport } from './routes/index'
import { Route as IngestSplatRouteImport } from './routes/ingest.$'
import { Route as ApiBurritoConsiderRouteImport } from './routes/api/burrito/consider'
import { Route as ApiAuthLoginRouteImport } from './routes/api/auth/login'

const ProfileRoute = ProfileRouteImport.update({
  id: '/profile',
  path: '/profile',
  getParentRoute: () => rootRouteImport,
} as any)
const BurritoRoute = BurritoRouteImport.update({
  id: '/burrito',
  path: '/burrito',
  getParentRoute: () => rootRouteImport,
} as any)
const IndexRoute = IndexRouteImport.update({
  id: '/',
  path: '/',
  getParentRoute: () => rootRouteImport,
} as any)
const IngestSplatRoute = IngestSplatRouteImport.update({
  id: '/ingest/$',
  path: '/ingest/$',
  getParentRoute: () => rootRouteImport,
} as any)
const ApiBurritoConsiderRoute = ApiBurritoConsiderRouteImport.update({
  id: '/api/burrito/consider',
  path: '/api/burrito/consider',
  getParentRoute: () => rootRouteImport,
} as any)
const ApiAuthLoginRoute = ApiAuthLoginRouteImport.update({
  id: '/api/auth/login',
  path: '/api/auth/login',
  getParentRoute: () => rootRouteImport,
} as any)

export interface FileRoutesByFullPath {
  '/': typeof IndexRoute
  '/burrito': typeof BurritoRoute
  '/profile': typeof ProfileRoute
  '/ingest/$': typeof IngestSplatRoute
  '/api/auth/login': typeof ApiAuthLoginRoute
  '/api/burrito/consider': typeof ApiBurritoConsiderRoute
}
export interface FileRoutesByTo {
  '/': typeof IndexRoute
  '/burrito': typeof BurritoRoute
  '/profile': typeof ProfileRoute
  '/ingest/$': typeof IngestSplatRoute
  '/api/auth/login': typeof ApiAuthLoginRoute
  '/api/burrito/consider': typeof ApiBurritoConsiderRoute
}
export interface FileRoutesById {
  __root__: typeof rootRouteImport
  '/': typeof IndexRoute
  '/burrito': typeof BurritoRoute
  '/profile': typeof ProfileRoute
  '/ingest/$': typeof IngestSplatRoute
  '/api/auth/login': typeof ApiAuthLoginRoute
  '/api/burrito/consider': typeof ApiBurritoConsiderRoute
}
export interface FileRouteTypes {
  fileRoutesByFullPath: FileRoutesByFullPath
  fullPaths:
    | '/'
    | '/burrito'
    | '/profile'
    | '/ingest/$'
    | '/api/auth/login'
    | '/api/burrito/consider'
  fileRoutesByTo: FileRoutesByTo
  to:
    | '/'
    | '/burrito'
    | '/profile'
    | '/ingest/$'
    | '/api/auth/login'
    | '/api/burrito/consider'
  id:
    | '__root__'
    | '/'
    | '/burrito'
    | '/profile'
    | '/ingest/$'
    | '/api/auth/login'
    | '/api/burrito/consider'
  fileRoutesById: FileRoutesById
}
export interface RootRouteChildren {
  IndexRoute: typeof IndexRoute
  BurritoRoute: typeof BurritoRoute
  ProfileRoute: typeof ProfileRoute
  IngestSplatRoute: typeof IngestSplatRoute
  ApiAuthLoginRoute: typeof ApiAuthLoginRoute
  ApiBurritoConsiderRoute: typeof ApiBurritoConsiderRoute
}

declare module '@tanstack/react-router' {
  interface FileRoutesByPath {
    '/profile': {
      id: '/profile'
      path: '/profile'
      fullPath: '/profile'
      preLoaderRoute: typeof ProfileRouteImport
      parentRoute: typeof rootRouteImport
    }
    '/burrito': {
      id: '/burrito'
      path: '/burrito'
      fullPath: '/burrito'
      preLoaderRoute: typeof BurritoRouteImport
      parentRoute: typeof rootRouteImport
    }
    '/': {
      id: '/'
      path: '/'
      fullPath: '/'
      preLoaderRoute: typeof IndexRouteImport
      parentRoute: typeof rootRouteImport
    }
    '/ingest/$': {
      id: '/ingest/$'
      path: '/ingest/$'
      fullPath: '/ingest/$'
      preLoaderRoute: typeof IngestSplatRouteImport
      parentRoute: typeof rootRouteImport
    }
    '/api/burrito/consider': {
      id: '/api/burrito/consider'
      path: '/api/burrito/consider'
      fullPath: '/api/burrito/consider'
      preLoaderRoute: typeof ApiBurritoConsiderRouteImport
      parentRoute: typeof rootRouteImport
    }
    '/api/auth/login': {
      id: '/api/auth/login'
      path: '/api/auth/login'
      fullPath: '/api/auth/login'
      preLoaderRoute: typeof ApiAuthLoginRouteImport
      parentRoute: typeof rootRouteImport
    }
  }
}

const rootRouteChildren: RootRouteChildren = {
  IndexRoute: IndexRoute,
  BurritoRoute: BurritoRoute,
  ProfileRoute: ProfileRoute,
  IngestSplatRoute: IngestSplatRoute,
  ApiAuthLoginRoute: ApiAuthLoginRoute,
  ApiBurritoConsiderRoute: ApiBurritoConsiderRoute,
}
export const routeTree = rootRouteImport
  ._addFileChildren(rootRouteChildren)
  ._addFileTypes<FileRouteTypes>()

import type { getRouter } from './router.tsx'
import type { createStart } from '@tanstack/react-start'
declare module '@tanstack/react-start' {
  interface Register {
    ssr: true
    router: Awaited<ReturnType<typeof getRouter>>
  }
}

```

---

## src/utils/posthog-server.ts

```ts
import { PostHog } from 'posthog-node'

let posthogClient: PostHog | null = null
let hasWarnedMissingToken = false

export function getPostHogClient(): PostHog | null {
  const rawToken =
    process.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN ??
    import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN
  const token =
    typeof rawToken === 'string' && rawToken.trim()
      ? rawToken.trim()
      : undefined

  // Return null when the project token is missing instead of constructing a client with an empty fallback key.
  if (!token) {
    if (
      !import.meta.env.PROD &&
      process.env.NODE_ENV !== 'production' &&
      !hasWarnedMissingToken
    ) {
      hasWarnedMissingToken = true
      console.warn(
        'VITE_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once VITE_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return null
  }

  if (!posthogClient) {
    posthogClient = new PostHog(token, {
      host:
        process.env.VITE_PUBLIC_POSTHOG_HOST ||
        import.meta.env.VITE_PUBLIC_POSTHOG_HOST ||
        'https://us.i.posthog.com',
      flushAt: 1,
      flushInterval: 0,
      requestTimeout: 2000,
      fetchRetryCount: 0,
      enableExceptionAutocapture: true,
    })
  }
  return posthogClient
}

```

---

## vite.config.ts

```ts
import { defineConfig } from 'vite'
import { tanstackStart } from '@tanstack/react-start/plugin/vite'
import viteReact from '@vitejs/plugin-react'
import viteTsConfigPaths from 'vite-tsconfig-paths'

const config = defineConfig({
  plugins: [
    // this is the plugin that enables path aliases
    viteTsConfigPaths({
      projects: ['./tsconfig.json'],
    }),
    tanstackStart(),
    viteReact(),
  ],
})

export default config

```

---

