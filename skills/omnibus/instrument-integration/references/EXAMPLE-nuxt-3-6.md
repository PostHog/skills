# PostHog nuxt-3-6 Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/nuxt-3-6

---

## README.md

# PostHog Nuxt 3.6 example

This is a [Nuxt 3.6](https://nuxt.com) example demonstrating PostHog integration with product analytics, session replay, feature flags, and error tracking.

Nuxt 3.0 through 3.6 **does not** support the `@posthog/nuxt` package. You must use the `posthog-js` and `posthog-node` packages directly instead. This example also does not cover automatic source map uploads, which are only available through the `@posthog/nuxt` package.

Nuxt 2.x is also distinctly different, [follow this guide instead](https://posthog.com/docs/libraries/nuxt-js-2).

## Features

- **Product Analytics**: Track user events and behaviors
- **Session Replay**: Record and replay user sessions
- **Error Tracking**: Capture and track errors
- **User Authentication**: Demo login system with PostHog user identification
- **Server-side & Client-side Tracking**: Examples of both tracking methods
- **SSR Support**: Server-side rendering with Nuxt 3.6

## Getting Started

### 1. Install Dependencies

```bash
npm install
# or
pnpm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` in the root directory and set your project token:

```bash
NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN=
NUXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings). Leave `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN` blank until you have a real token. When the token is unset, the app still builds and boots: outside production `nuxt.config.ts` logs a warning naming `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN`, the client plugin logs an error in development, and PostHog is not initialized.

### 3. Run the Development Server

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the app.

## Project Structure

```
├── assets/
│   └── css/
│       └── main.css          # Global styles
├── components/
│   └── Header.vue            # Navigation header with auth state
├── composables/
│   └── useAuth.ts            # Authentication composable with session restore
├── pages/
│   ├── index.vue             # Home/Login page
│   ├── burrito.vue           # Demo feature page with event tracking
│   └── profile.vue           # User profile with error tracking demo
├── plugins/
│   └── posthog.client.ts     # Client-side PostHog plugin
├── server/
│   ├── api/
│   │   ├── auth/
│   │   │   └── login.post.ts # Login API with server-side tracking
│   │   └── burrito/
│   │       └── consider.post.ts # Burrito API with server-side tracking
│   ├── routes/
│   │   └── burrito-relay/
│   │       └── [...path].ts  # Reverse proxy to PostHog
│   └── utils/
│       ├── posthog.ts        # Shared server-side PostHog client singleton
│       └── users.ts          # In-memory user storage utilities
├── types/
│   └── nuxt-app.d.ts          # TypeScript declarations for PostHog
├── app.vue                    # Root component
└── nuxt.config.ts             # Nuxt configuration
```

## Key Integration Points

### Client-side initialization (`plugins/posthog.client.ts`)

```typescript
import { defineNuxtPlugin, useRuntimeConfig } from '#imports'
import posthog from 'posthog-js'
import type { PostHog, PostHogInterface } from 'posthog-js'

export default defineNuxtPlugin((nuxtApp) => {
  const runtimeConfig = useRuntimeConfig()
  const rawKey = runtimeConfig.public.posthog?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  if (!publicKey) {
    if (import.meta.env.DEV) {
      console.error(
        'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return { provide: { posthog: undefined as PostHog | undefined } }
  }

  const posthogClient = posthog.init(publicKey, {
    api_host: '/burrito-relay',
    ui_host: String(runtimeConfig.public.posthog.host || '').includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
    defaults: runtimeConfig.public.posthog.posthogDefaults as any,
    tracing_headers: [window.location.hostname],
    loaded: (posthog: PostHogInterface) => {
      if (import.meta.env.MODE === 'development') posthog.debug()
    },
  })

  nuxtApp.hook('vue:error', (error) => {
    posthogClient.captureException(error)
  })

  return {
    provide: {
      posthog: posthogClient as PostHog,
    },
  }
})
```

The session and distinct ID are automatically passed to the backend via the `X-POSTHOG-SESSION-ID` and `X-POSTHOG-DISTINCT-ID` headers when `tracing_headers` is configured in `posthog.init`.

### User identification (`pages/index.vue` and `composables/useAuth.ts`)

Identify the user with their stable user ID on login and when restoring a logged-in session from `localStorage` on page reload, keeping `username` in person properties:

```typescript
const { $posthog: posthog } = useNuxtApp()

const handleSubmit = async () => {
  const trimmedUsername = username.value.trim()
  if (!trimmedUsername || !password.value) return

  const success = await auth.login(trimmedUsername, password.value)
  if (success && auth.user.value?.id) {
    posthog?.identify(auth.user.value.id, { username: auth.user.value.username })
    posthog?.capture('user_logged_in')
  }
}
```

Do not call `identify()` on the server when the client already identifies the user and forwards tracing headers.

### Server-side PostHog singleton (`server/utils/posthog.ts`)

Create one `posthog-node` client per server process and return `null` when the token is unconfigured:

```typescript
import { PostHog } from 'posthog-node'
import { useRuntimeConfig } from '#imports'

let posthogClient: PostHog | null = null
let hasWarnedMissingToken = false

export function useServerPostHog(): PostHog | null {
  const runtimeConfig = useRuntimeConfig()
  const rawKey = runtimeConfig.public.posthog?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  if (!publicKey) {
    if (process.env.NODE_ENV !== 'production' && !hasWarnedMissingToken) {
      hasWarnedMissingToken = true
      console.warn(
        'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return null
  }

  if (!posthogClient) {
    posthogClient = new PostHog(publicKey, {
      host: runtimeConfig.public.posthog?.host || 'https://us.i.posthog.com',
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

### Server-side API routes (`server/api/auth/login.post.ts`, `server/api/burrito/consider.post.ts`)

Server-side API routes reuse the singleton client and read `x-posthog-session-id` and `x-posthog-distinct-id` from incoming request headers, skipping capture when `distinctId` is absent instead of falling back to `user.id`:

```typescript
import { useServerPostHog } from '~/server/utils/posthog'
import { getHeader } from 'h3'

export default defineEventHandler(async (event) => {
  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  if (posthog && distinctId) {
    await posthog.withContext(
      { sessionId: sessionId || undefined, distinctId },
      async () => {
        posthog.capture({
          event: 'server_login',
          distinctId,
          properties: {
            $session_id: sessionId || undefined,
            is_new_user: isNewUser,
            source: 'api',
          },
        })
      },
    )

    await posthog.flush().catch(() => {})
  }
})
```

### Event tracking (`pages/burrito.vue`)

Keep PII such as `username` out of event properties:

```typescript
const { $posthog } = useNuxtApp()

$posthog?.capture('burrito_considered', {
  total_considerations: response.user.burritoConsiderations,
})
```

### Error tracking (`plugins/posthog.client.ts`, `pages/profile.vue`)

Errors are captured on both unhandled Vue component errors and manual error boundaries:

1. **Vue error hook**. The `vue:error` hook in `plugins/posthog.client.ts` automatically captures Vue errors:
```typescript
nuxtApp.hook('vue:error', (error) => {
  posthogClient.captureException(error)
})
```

2. **Manual error capture** in components (`pages/profile.vue`):
```typescript
const triggerTestError = () => {
  try {
    throw new Error('Test error for PostHog error tracking')
  } catch (err) {
    posthog?.captureException(err as Error)
  }
}
```

### Accessing PostHog in components

PostHog is accessed via `useNuxtApp()`:

```typescript
const { $posthog: posthog } = useNuxtApp()
posthog?.capture('event_name', { property: 'value' })
```

TypeScript types are provided via `types/nuxt-app.d.ts`:

```typescript
import type { PostHog } from 'posthog-js'

declare module '#app' {
  interface NuxtApp {
    $posthog: PostHog | undefined
  }
}
```

## Reverse proxy

Ad blockers drop events sent to PostHog's domain. This example sends events to its own domain instead: the server route in `server/routes/burrito-relay/[...path].ts` forwards them to PostHog, and the client sets `api_host` to `/burrito-relay` and `ui_host` to your PostHog app URL so toolbar links still work. The route and `ui_host` follow the region in `NUXT_PUBLIC_POSTHOG_HOST`, so setting it to `https://eu.i.posthog.com` sends events to EU Cloud through `eu.i.posthog.com` and `eu-assets.i.posthog.com`. The proxy path is arbitrary, so pick your own and avoid names like `/posthog` or `/analytics`.

Server routes don't exist with `nuxt generate`, and all PostHog traffic passes through your deployment. If your app can't proxy itself, use PostHog's [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy), which is free for PostHog Cloud users.

## Learn More

- [PostHog Documentation](https://posthog.com/docs)
- [Nuxt 3 Documentation](https://nuxt.com/docs)
- [PostHog JavaScript Integration Guide](https://posthog.com/docs/libraries/js)

---

## .env.example

```example
NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN=
NUXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

```

---

## app.vue

```vue
<template>
  <div>
    <NuxtRouteAnnouncer />
    <Header />
    <main>
      <NuxtPage />
    </main>
  </div>
</template>

```

---

## components/Header.vue

```vue
<template>
  <header class="header">
    <div class="header-container">
      <nav>
        <NuxtLink to="/">Home</NuxtLink>
        <template v-if="user">
          <NuxtLink to="/burrito">Burrito Consideration</NuxtLink>
          <NuxtLink to="/profile">Profile</NuxtLink>
        </template>
      </nav>
      <div class="user-section">
        <template v-if="user">
          <span>Welcome, {{ user.username }}!</span>
          <button @click="handleLogout" class="btn-logout">
            Logout
          </button>
        </template>
        <template v-else>
          <span>Not logged in</span>
        </template>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
const auth = useAuth()
const user = computed(() => auth.user.value)
const { $posthog: posthog } = useNuxtApp()

const handleLogout = () => {
  // Only capture logout and reset PostHog when logging out of an authenticated session.
  if (!user.value) return
  posthog?.capture('user_logged_out')
  posthog?.reset()
  auth.logout()
}
</script>

```

---

## composables/useAuth.ts

```ts
interface User {
  id: string
  username: string
  burritoConsiderations: number
}

const STORAGE_KEY = 'currentUser'
const users = new Map<string, User>()
let restoredUserId: string | null = null

function readStoredUser(): User | null {
  if (typeof window === 'undefined') return null
  const raw = localStorage.getItem(STORAGE_KEY)
  if (!raw) return null
  try {
    const parsed = JSON.parse(raw) as Partial<User>
    if (typeof parsed?.id === 'string' && parsed.id.trim() && typeof parsed?.username === 'string' && parsed.username.trim()) {
      return {
        id: parsed.id,
        username: parsed.username,
        burritoConsiderations: typeof parsed.burritoConsiderations === 'number' ? parsed.burritoConsiderations : 0,
      }
    }
  } catch {
    // Ignore legacy or malformed storage values and remove them cleanly.
  }
  localStorage.removeItem(STORAGE_KEY)
  return null
}

export const useAuth = () => {
  const user = useState<User | null>('auth-user', () => readStoredUser())

  // Restore persisted user state on the client after SSR hydration and re-identify with the stable user ID.
  if (typeof window !== 'undefined') {
    if (!user.value) {
      const stored = readStoredUser()
      if (stored) {
        user.value = stored
        users.set(stored.username, stored)
      }
    }
    if (user.value?.id && restoredUserId !== user.value.id) {
      restoredUserId = user.value.id
      const { $posthog } = useNuxtApp()
      $posthog?.identify(user.value.id, { username: user.value.username })
    }
  }

  const login = async (username: string, password: string): Promise<boolean> => {
    const trimmedUsername = username.trim()
    // Reject empty credentials before calling the API or identifying a user.
    if (!trimmedUsername || !password) {
      return false
    }

    try {
      const response = await $fetch('/api/auth/login', {
        method: 'POST',
        body: { username: trimmedUsername, password },
      })

      if (response.success && response.user?.id) {
        user.value = response.user
        users.set(trimmedUsername, response.user)
        restoredUserId = response.user.id

        if (typeof window !== 'undefined') {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(response.user))
        }

        return true
      }
      return false
    } catch (err) {
      console.error('Login error:', err)
      return false
    }
  }

  const logout = () => {
    user.value = null
    restoredUserId = null
    if (typeof window !== 'undefined') {
      localStorage.removeItem(STORAGE_KEY)
    }
  }

  const setUser = (newUser: User) => {
    user.value = newUser
    users.set(newUser.username, newUser)
    if (typeof window !== 'undefined') {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(newUser))
    }
  }

  const incrementBurritoConsiderations = () => {
    if (user.value) {
      const updated = {
        ...user.value,
        burritoConsiderations: user.value.burritoConsiderations + 1,
      }
      user.value = updated
      users.set(updated.username, updated)
      if (typeof window !== 'undefined') {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(updated))
      }
    }
  }

  return {
    user,
    login,
    logout,
    setUser,
    incrementBurritoConsiderations,
  }
}

```

---

## nuxt.config.ts

```ts
// Read the project token without an empty-string fallback so unconfigured environments stay uninitialized cleanly.
const rawPosthogToken = process.env.NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN
const posthogToken = rawPosthogToken?.trim() ? rawPosthogToken.trim() : undefined

if (!posthogToken && process.env.NODE_ENV !== 'production') {
  console.warn('NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured')
}

// https://nuxt.com/docs/api/configuration/nuxt-config
export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  devtools: { enabled: true },
  css: ['~/assets/css/main.css'],
  runtimeConfig: {
    public: {
      posthog: {
        publicKey: posthogToken,
        host: process.env.NUXT_PUBLIC_POSTHOG_HOST?.trim() || 'https://us.i.posthog.com',
        posthogDefaults: '2026-08-30',
      },
    },
  },
})

```

---

## pages/burrito.vue

```vue
<template>
  <div class="container">
    <h1>Burrito consideration zone</h1>
    <p>Take a moment to truly consider the potential of burritos.</p>

    <div style="text-align: center">
      <button
        @click="handleConsideration"
        class="btn-burrito"
      >
        I have considered the burrito potential
      </button>

      <p v-if="hasConsidered" class="success">
        Thank you for your consideration! Count: {{ user?.burritoConsiderations }}
      </p>
    </div>

    <div class="stats">
      <h3>Consideration stats</h3>
      <p>Total considerations: {{ user?.burritoConsiderations }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
const auth = useAuth()
const user = computed(() => auth.user.value)
const router = useRouter()
const hasConsidered = ref(false)
const { $posthog } = useNuxtApp()

// Redirect to home if not logged in
watchEffect(() => {
  if (!user.value) {
    router.push('/')
  }
})

const handleConsideration = async () => {
  if (!user.value) return

  try {
    const response = await $fetch('/api/burrito/consider', {
      method: 'POST',
      body: { username: user.value.username },
    })

    if (response.success && response.user) {
      auth.setUser(response.user)
      hasConsidered.value = true

      // Client-side tracking without PII such as username in event properties.
      $posthog?.capture('burrito_considered', {
        total_considerations: response.user.burritoConsiderations,
      })

      setTimeout(() => {
        hasConsidered.value = false
      }, 2000)
    }
  } catch (err) {
    console.error('Error considering burrito:', err)
  }
}
</script>

```

---

## pages/index.vue

```vue
<template>
  <div class="container">
    <template v-if="user">
      <h1>Welcome back, {{ user.username }}!</h1>
      <p>You are logged in. Feel free to explore:</p>
      <ul>
        <li>Consider the potential of burritos</li>
        <li>View your profile and statistics</li>
      </ul>
    </template>
    <template v-else>
      <h1>Welcome to Burrito Consideration App</h1>
      <p>Please sign in to begin your burrito journey</p>

      <form @submit.prevent="handleSubmit" class="form">
        <div class="form-group">
          <label for="username">Username:</label>
          <input
            type="text"
            id="username"
            v-model="username"
            placeholder="Enter any username"
          />
        </div>

        <div class="form-group">
          <label for="password">Password:</label>
          <input
            type="password"
            id="password"
            v-model="password"
            placeholder="Enter any password"
          />
        </div>

        <p v-if="error" class="error">{{ error }}</p>

        <button type="submit" class="btn-primary">Sign In</button>
      </form>

      <p class="note">
        Note: This is a demo app. Use any username and password to sign in.
      </p>
    </template>
  </div>
</template>

<script setup lang="ts">
const auth = useAuth()
const user = computed(() => auth.user.value)
const username = ref('')
const password = ref('')
const error = ref('')
const { $posthog: posthog } = useNuxtApp()

const handleSubmit = async () => {
  error.value = ''
  const trimmedUsername = username.value.trim()

  // Reject blank credentials before attempting login, identify, or capture.
  if (!trimmedUsername || !password.value) {
    error.value = 'Please provide both username and password'
    return
  }

  const success = await auth.login(trimmedUsername, password.value)
  if (success && auth.user.value?.id) {
    // Identify with the stable user ID and keep username in person properties.
    posthog?.identify(auth.user.value.id, { username: auth.user.value.username })

    // Capture login event
    posthog?.capture('user_logged_in')

    username.value = ''
    password.value = ''
  } else {
    error.value = 'Please provide both username and password'
  }
}
</script>

```

---

## pages/profile.vue

```vue
<template>
  <div class="container">
    <h1>User Profile</h1>

    <div class="stats">
      <h2>Your Information</h2>
      <p><strong>Username:</strong> {{ user?.username }}</p>
      <p><strong>Burrito Considerations:</strong> {{ user?.burritoConsiderations }}</p>
    </div>

    <div style="margin-top: 2rem">
      <button @click="triggerTestError" class="btn-primary" style="background-color: #dc3545">
        Trigger Test Error (for PostHog)
      </button>
    </div>

    <div style="margin-top: 2rem">
      <h3>Your Burrito Journey</h3>
      <template v-if="user">
        <p v-if="user.burritoConsiderations === 0">
          You haven't considered any burritos yet. Visit the Burrito Consideration page to start!
        </p>
        <p v-else-if="user.burritoConsiderations === 1">
          You've considered the burrito potential once. Keep going!
        </p>
        <p v-else-if="user.burritoConsiderations < 5">
          You're getting the hang of burrito consideration!
        </p>
        <p v-else-if="user.burritoConsiderations < 10">
          You're becoming a burrito consideration expert!
        </p>
        <p v-else>
          You are a true burrito consideration master! 🌯
        </p>
      </template>
    </div>
  </div>
</template>

<script setup lang="ts">
const auth = useAuth()
const user = computed(() => auth.user.value)
const router = useRouter()
const { $posthog: posthog } = useNuxtApp()

// Redirect to home if not logged in
watchEffect(() => {
  if (!user.value) {
    router.push('/')
  }
})

const triggerTestError = () => {
  try {
    throw new Error('Test error for PostHog error tracking')
  } catch (err) {
    console.error('Captured error:', err)
    posthog?.captureException(err as Error)
  }
}
</script>

```

---

## plugins/posthog.client.ts

```ts
import { defineNuxtPlugin, useRuntimeConfig } from '#imports'
import posthog from 'posthog-js'
import type { PostHog, PostHogInterface } from 'posthog-js'

export default defineNuxtPlugin((nuxtApp) => {
  const runtimeConfig = useRuntimeConfig()
  const rawKey = runtimeConfig.public.posthog?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  // Leave the client uninitialized when the token is missing instead of passing an empty key, and log an error in development.
  if (!publicKey) {
    if (import.meta.env.DEV) {
      console.error(
        'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return { provide: { posthog: undefined as PostHog | undefined } }
  }

  const posthogClient = posthog.init(publicKey, {
    // Events go through the server route in server/routes/burrito-relay
    api_host: '/burrito-relay',
    // The PostHog app for the region in NUXT_PUBLIC_POSTHOG_HOST
    ui_host: String(runtimeConfig.public.posthog.host || '').includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
    defaults: runtimeConfig.public.posthog.posthogDefaults as any,
    // Automatically add X-POSTHOG-SESSION-ID and X-POSTHOG-DISTINCT-ID headers
    // to same-origin requests so server-side events join the same session.
    tracing_headers: [window.location.hostname],
    loaded: (posthog: PostHogInterface) => {
      if (import.meta.env.MODE === 'development') posthog.debug()
    },
  })

  nuxtApp.hook('vue:error', (error) => {
    posthogClient.captureException(error)
  })

  return {
    provide: {
      posthog: posthogClient as PostHog,
    },
  }
})

```

---

## public/robots.txt

```txt
User-Agent: *
Disallow:

```

---

## server/api/auth/login.post.ts

```ts
import { getOrCreateUser, users } from '~/server/utils/users'
import { useServerPostHog } from '~/server/utils/posthog'
import { getHeader } from 'h3'

export default defineEventHandler(async (event) => {
  if (event.node.req.method !== 'POST') {
    throw createError({
      statusCode: 405,
      statusMessage: 'Method Not Allowed',
    })
  }

  const body = await readBody(event)
  const { username, password } = body || {}
  const trimmedUsername = typeof username === 'string' ? username.trim() : ''

  // Reject missing credentials early so login never creates or tracks a blank user identity.
  if (!trimmedUsername || !password) {
    throw createError({
      statusCode: 400,
      statusMessage: 'Username and password required',
    })
  }

  const isNewUser = !users.has(trimmedUsername)
  const user = getOrCreateUser(trimmedUsername)

  // Read tracing headers forwarded automatically from posthog-js.
  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  // Only capture when x-posthog-distinct-id is present, never falling back to user.id or a shared anonymous string.
  if (posthog && distinctId) {
    await posthog.withContext(
      { sessionId: sessionId || undefined, distinctId },
      async () => {
        posthog.capture({
          event: 'server_login',
          distinctId,
          properties: {
            $session_id: sessionId || undefined,
            is_new_user: isNewUser,
            source: 'api',
          },
        })
      },
    )

    // Flush queued events in this short-lived handler and ignore delivery errors so login still succeeds.
    await posthog.flush().catch(() => {})
  }

  return {
    success: true,
    user: { ...user },
  }
})

```

---

## server/api/burrito/consider.post.ts

```ts
import { users, incrementBurritoConsiderations } from '~/server/utils/users'
import { useServerPostHog } from '~/server/utils/posthog'
import { getHeader } from 'h3'

export default defineEventHandler(async (event) => {
  if (event.node.req.method !== 'POST') {
    throw createError({
      statusCode: 405,
      statusMessage: 'Method Not Allowed',
    })
  }

  const body = await readBody(event)
  const { username } = body || {}
  const trimmedUsername = typeof username === 'string' ? username.trim() : ''

  if (!trimmedUsername) {
    throw createError({
      statusCode: 400,
      statusMessage: 'Username required',
    })
  }

  if (!users.has(trimmedUsername)) {
    throw createError({
      statusCode: 404,
      statusMessage: 'User not found',
    })
  }

  // Increment burrito considerations (fake, in-memory)
  const user = incrementBurritoConsiderations(trimmedUsername)

  // Read tracing headers forwarded automatically from posthog-js.
  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  // Only capture when x-posthog-distinct-id is present, never falling back to user.id or a shared anonymous string.
  if (posthog && distinctId) {
    await posthog.withContext(
      { sessionId: sessionId || undefined, distinctId },
      async () => {
        posthog.capture({
          event: 'burrito_considered',
          distinctId,
          properties: {
            $session_id: sessionId || undefined,
            total_considerations: user.burritoConsiderations,
            source: 'api',
          },
        })
      },
    )

    // Flush queued events in this short-lived handler and ignore delivery errors so the request never stalls or fails.
    await posthog.flush().catch(() => {})
  }

  return {
    success: true,
    user: { ...user },
  }
})

```

---

## server/routes/burrito-relay/[...path].ts

```ts
export default defineEventHandler(async (event) => {
  const path = event.context.params?.path || ''
  const url = getRequestURL(event)
  const search = url.search || ''

  // Proxy to the region in NUXT_PUBLIC_POSTHOG_HOST: us.i.posthog.com or eu.i.posthog.com
  const apiHostname = new URL(process.env.NUXT_PUBLIC_POSTHOG_HOST || 'https://us.i.posthog.com').hostname
  const useAssetHost = path.startsWith('static/') || path.startsWith('array/')
  const hostname = useAssetHost
    ? apiHostname.replace('.i.posthog.com', '-assets.i.posthog.com')
    : apiHostname

  const targetUrl = `https://${hostname}/${path}${search}`

  // Forward headers, excluding ones that shouldn't be proxied
  const headers = new Headers()
  const excludedHeaders = ['host', 'connection', 'content-length', 'transfer-encoding', 'accept-encoding', 'cookie']

  const requestHeaders = getRequestHeaders(event)
  for (const [key, value] of Object.entries(requestHeaders)) {
    const name = key.toLowerCase()
    // Forward PostHog keys (Bearer phc_, phs_ or phx_), which the SDKs need. Strip any other credentials.
    // To allow an older key without one of these prefixes, also match its exact 'Bearer <key>' value.
    const isNonBearerAuth = name === 'authorization' && !/^Bearer ph[csx]_/.test(value ?? '')
    if (value && !excludedHeaders.includes(name) && !isNonBearerAuth) {
      headers.set(key, value)
    }
  }

  headers.set('host', hostname)

  // Forward client IP for geolocation
  const clientIp = getHeader(event, 'x-forwarded-for') || getRequestIP(event)
  if (clientIp) {
    headers.set('x-forwarded-for', clientIp)
  }

  // Read body as binary buffer to preserve gzip compression
  const body = event.method !== 'GET' && event.method !== 'HEAD'
    ? await readRawBody(event, false)
    : undefined

  const response = await fetch(targetUrl, {
    method: event.method,
    headers,
    body,
  })

  // Copy response headers, excluding problematic ones
  for (const [key, value] of response.headers.entries()) {
    if (!['content-encoding', 'content-length', 'transfer-encoding'].includes(key.toLowerCase())) {
      setResponseHeader(event, key, value)
    }
  }

  setResponseStatus(event, response.status)

  // Return binary response
  const arrayBuffer = await response.arrayBuffer()
  return Buffer.from(arrayBuffer)
})

```

---

## server/utils/posthog.ts

```ts
import { PostHog } from 'posthog-node'
import { useRuntimeConfig } from '#imports'

let posthogClient: PostHog | null = null
let hasWarnedMissingToken = false

export function useServerPostHog(): PostHog | null {
  const runtimeConfig = useRuntimeConfig()
  const rawKey = runtimeConfig.public.posthog?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  // Return null when the project token is missing instead of constructing a client with an empty key or disabled flag.
  if (!publicKey) {
    if (process.env.NODE_ENV !== 'production' && !hasWarnedMissingToken) {
      hasWarnedMissingToken = true
      console.warn(
        'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return null
  }

  if (!posthogClient) {
    posthogClient = new PostHog(publicKey, {
      host: runtimeConfig.public.posthog?.host || 'https://us.i.posthog.com',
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

## server/utils/users.ts

```ts
interface User {
  id: string
  username: string
  burritoConsiderations: number
}

// Shared in-memory storage for users (fake, no database)
export const users = new Map<string, User>()

export function getOrCreateUser(username: string): User {
  let user = users.get(username)
  
  if (!user) {
    user = { 
      id: crypto.randomUUID(),
      username, 
      burritoConsiderations: 0 
    }
    users.set(username, user)
  }
  
  return user
}

export function incrementBurritoConsiderations(username: string): User {
  const user = users.get(username)
  
  if (!user) {
    throw new Error('User not found')
  }
  
  user.burritoConsiderations++
  users.set(username, user)
  
  return { ...user }
}

```

---

## types/nuxt-app.d.ts

```ts
import type { PostHog } from 'posthog-js'

declare module '#app' {
  interface NuxtApp {
    $posthog: PostHog | undefined
  }
}

export {}

```

---

