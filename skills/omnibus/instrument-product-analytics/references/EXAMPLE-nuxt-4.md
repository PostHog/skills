# PostHog nuxt-4 Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/nuxt-4

---

## README.md

# PostHog Nuxt 4 example

This is a [Nuxt 4](https://nuxt.com) example demonstrating PostHog integration with product analytics, session replay, feature flags, and error tracking.

Nuxt 4 supports the `@posthog/nuxt` package, which provides automatic PostHog integration with built-in error tracking, source map uploads, and simplified configuration. This is the recommended approach for Nuxt 4+.

For Nuxt 3.0 through 3.6, you must use the `posthog-js` and `posthog-node` packages directly instead. See the [Nuxt 3.6 example](../nuxt-3-6) for that approach.

## Features

- **Product Analytics**: Track user events and behaviors
- **Session Replay**: Record and replay user sessions
- **Error Tracking**: Automatic error capture on both client and server
- **Source Maps**: Automatic source map uploads when *building for production*
- **User Authentication**: Demo login system with PostHog user identification
- **Server-side & Client-side Tracking**: Examples of both tracking methods
- **SSR Support**: Server-side rendering with Nuxt 4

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

# Optional: only needed to upload source maps
PROJECT_ID=
PERSONAL_API_KEY=
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings). Leave `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN` blank until you have a real token. When the token is unset, the app still builds and boots: outside production `nuxt.config.ts` logs a warning naming `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN`, the client plugin logs an error in development, and `@posthog/nuxt` and the server client stay uninitialized.

For source map uploads, set both `PROJECT_ID` from [PostHog environment variables](https://app.posthog.com/settings/environment#variables) and `PERSONAL_API_KEY` from [PostHog user API keys](https://app.posthog.com/settings/user-api-keys) (requires `organization:read` and `error_tracking:write` scopes).

### 3. Run the Development Server

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the app.

## Project Structure

```
├── app/
│   ├── components/
│   │   └── AppHeader.vue        # Navigation header with auth state
│   ├── composables/
│   │   ├── useAuth.ts           # Authentication composable with session restore
│   │   └── usePostHog.ts        # Safe fallback composable when token is unset
│   ├── middleware/
│   │   └── auth.ts              # Authentication middleware
│   ├── pages/
│   │   ├── index.vue            # Home/Login page
│   │   ├── burrito.vue          # Demo feature page with event tracking
│   │   └── profile.vue          # User profile with error tracking demo
│   ├── plugins/
│   │   └── posthog-check.client.ts # Dev browser console check for missing token
│   ├── utils/
│   │   └── formValidation.ts    # Form validation utilities
│   └── app.vue                  # Root component
├── assets/
│   └── css/
│       └── main.css             # Global styles
├── server/
│   ├── api/
│   │   ├── auth/
│   │   │   └── login.post.ts    # Login API with server-side tracking
│   │   └── burrito/
│   │       └── consider.post.ts # Burrito consideration API with server-side tracking
│   ├── routes/
│   │   └── burrito-relay/
│   │       └── [...path].ts     # Reverse proxy to PostHog
│   └── utils/
│       ├── posthog.ts           # Server-side PostHog utility
│       └── users.ts             # In-memory user storage utilities
├── nuxt.config.ts               # Nuxt configuration with PostHog module
└── package.json
```

## Key Integration Points

### Module Configuration (`nuxt.config.ts`)

Nuxt 4 uses the `@posthog/nuxt` module for automatic PostHog integration when `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN` is configured, without empty-string token fallbacks:

```typescript
const rawPosthogToken = process.env.NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN
const posthogToken = rawPosthogToken?.trim() ? rawPosthogToken.trim() : undefined
const posthogHost = process.env.NUXT_PUBLIC_POSTHOG_HOST?.trim() || 'https://us.i.posthog.com'
const rawProjectId = process.env.PROJECT_ID
const posthogProjectId = rawProjectId?.trim() ? rawProjectId.trim() : undefined
const rawPersonalApiKey = process.env.PERSONAL_API_KEY
const posthogPersonalApiKey = rawPersonalApiKey?.trim() ? rawPersonalApiKey.trim() : undefined

export default defineNuxtConfig({
  modules: posthogToken ? ['@posthog/nuxt'] : [],
  runtimeConfig: {
    public: {
      posthog: {
        publicKey: posthogToken,
        host: posthogHost,
      },
    },
  },
  ...(posthogToken
    ? {
        posthogConfig: {
          publicKey: posthogToken,
          host: posthogHost,
          clientConfig: {
            api_host: '/burrito-relay',
            ui_host: posthogHost.includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
            defaults: '2026-08-30',
            capture_exceptions: true,
            tracing_headers: ['localhost', 'yourdomain.com'],
          },
          serverConfig: {
            enableExceptionAutocapture: true,
          },
          ...(posthogPersonalApiKey && posthogProjectId
            ? {
                sourcemaps: {
                  enabled: true,
                  projectId: posthogProjectId,
                  personalApiKey: posthogPersonalApiKey,
                  releaseName: 'my-application',
                  releaseVersion: '1.0.0',
                },
              }
            : {}),
        },
      }
    : {}),
})
```

**Key Points:**
- **Conditional initialization**. `@posthog/nuxt` only loads when `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN` is set, never passing `publicKey: ''`.
- **Error tracking**. Client-side capture uses `capture_exceptions: true`, and server-side capture uses `enableExceptionAutocapture: true`.
- **Source maps**. Source map uploads only enable when both `PERSONAL_API_KEY` and `PROJECT_ID` are set.
- **Session linking**. The `tracing_headers` option automatically adds `X-POSTHOG-SESSION-ID` and `X-POSTHOG-DISTINCT-ID` headers to requests.

### User identification (`app/pages/index.vue` and `app/composables/useAuth.ts`)

Identify the user with their stable user ID on login and when restoring a persisted session from `localStorage` on page reload, keeping `username` in person properties:

```typescript
const posthog = usePostHog()

const handleSubmit = async () => {
  const trimmedUsername = formData.username.trim()
  if (!trimmedUsername || !formData.password) return

  const success = await auth.login(trimmedUsername, formData.password)
  if (success && auth.user.value?.id) {
    posthog?.identify(auth.user.value.id, { username: auth.user.value.username })
    posthog?.capture('user_logged_in')
  }
}
```

Do not call `identify()` on the server when the client already identifies the user and forwards tracing headers.

### Server-side PostHog utility (`server/utils/posthog.ts`)

The server utility provides a shared `PostHog` client instance when configured and returns `null` when `NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN` is missing:

```typescript
import { PostHog } from 'posthog-node'

let client: PostHog | null = null
let hasWarnedMissingToken = false

export function useServerPostHog(): PostHog | null {
  const config = useRuntimeConfig()
  const posthogConfig = config.public.posthog
  const rawKey = posthogConfig?.publicKey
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

  if (!client) {
    client = new PostHog(publicKey, {
      host: posthogConfig?.host || 'https://us.i.posthog.com',
      flushAt: 1,
      flushInterval: 0,
      requestTimeout: 2000,
      fetchRetryCount: 0,
      enableExceptionAutocapture: true,
    })
  }
  return client
}
```

### Server-side API routes (`server/api/auth/login.post.ts`, `server/api/burrito/consider.post.ts`)

Server-side API routes read `x-posthog-session-id` and `x-posthog-distinct-id` from incoming headers, skip capture when `distinctId` is missing instead of falling back to `user.id`, keep PII out of event properties, and await `flush().catch(() => {})`:

```typescript
import { useServerPostHog } from '../../utils/posthog'
import { getOrCreateUser, users } from '../../utils/users'

export default defineEventHandler(async (event) => {
  const body = await readBody<{ username: string; password: string }>(event)
  const trimmedUsername = typeof body?.username === 'string' ? body.username.trim() : ''

  if (!trimmedUsername || !body?.password) {
    throw createError({
      statusCode: 400,
      message: 'Username and password required',
    })
  }

  const isNewUser = !users.has(trimmedUsername)
  const user = getOrCreateUser(trimmedUsername)

  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  if (posthog && distinctId) {
    posthog.capture({
      distinctId,
      event: 'server_login',
      properties: {
        $session_id: sessionId || undefined,
        isNewUser,
        source: 'api',
      },
    })

    await posthog.flush().catch(() => {})
  }

  return {
    success: true,
    user,
  }
})
```

### Event tracking (`app/pages/burrito.vue`)

The burrito consideration page demonstrates both client-side and server-side event tracking without PII in event properties:

```typescript
const posthog = usePostHog()

const handleConsideration = async () => {
  if (!user.value) return

  const response = await $fetch('/api/burrito/consider', {
    method: 'POST',
    body: { username: user.value.username },
  })

  if (response.success && response.user) {
    auth.setUser(response.user)
    hasConsidered.value = true

    posthog?.capture('burrito_considered', {
      total_considerations: response.user.burritoConsiderations,
    })
  }
}
```

### Error tracking

Errors are captured automatically in multiple ways:

1. **Automatic client-side capture**. The `@posthog/nuxt` module automatically captures Vue errors when `capture_exceptions: true` is set in `posthogConfig.clientConfig`.
2. **Automatic server-side capture**. The module automatically captures Nitro errors when `enableExceptionAutocapture: true` is set in `posthogConfig.serverConfig`.
3. **Manual error capture** in components (`app/pages/profile.vue`):
```typescript
const posthog = usePostHog()

const triggerTestError = () => {
  try {
    throw new Error('Test error for PostHog error tracking')
  } catch (err) {
    posthog?.captureException(err)
  }
}
```

### Accessing PostHog in components

PostHog is accessed via the `usePostHog()` composable:

```typescript
const posthog = usePostHog()
posthog?.capture('event_name', { property: 'value' })
```

## Differences from Nuxt 3.6

- **Module-based**: Uses `@posthog/nuxt` module instead of manual plugin setup
- **Automatic error tracking**: Built-in error capture on both client and server
- **Source map uploads**: Automatic source map uploads for better error tracking
- **Simplified API**: Uses `usePostHog()` composable instead of `useNuxtApp().$posthog`
- **Automatic imports**: In Nuxt 4 server routes, h3 functions (`defineEventHandler`, `readBody`, `createError`, `getHeader`) are auto-imported

## Reverse proxy

Ad blockers drop events sent to PostHog's domain. This example sends events to its own domain instead: the server route in `server/routes/burrito-relay/[...path].ts` forwards them to PostHog, and the client sets `api_host` to `/burrito-relay` and `ui_host` to your PostHog app URL so toolbar links still work. The route and `ui_host` follow the region in `NUXT_PUBLIC_POSTHOG_HOST`, so setting it to `https://eu.i.posthog.com` sends events to EU Cloud through `eu.i.posthog.com` and `eu-assets.i.posthog.com`. The proxy path is arbitrary, so pick your own and avoid names like `/posthog` or `/analytics`.

Server routes don't exist with `nuxt generate`, and all PostHog traffic passes through your deployment. If your app can't proxy itself, use PostHog's [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy), which is free for PostHog Cloud users.

## Learn More

- [PostHog Documentation](https://posthog.com/docs)
- [Nuxt 4 Documentation](https://nuxt.com/docs)
- [PostHog Nuxt Integration Guide](https://posthog.com/docs/libraries/nuxt-js)
- [@posthog/nuxt Package](https://www.npmjs.com/package/@posthog/nuxt)

---

## .env.example

```example
NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN=
NUXT_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

# Optional: only needed to upload source maps
PROJECT_ID=
PERSONAL_API_KEY=

```

---

## app/app.vue

```vue
<template>
  <div style="min-height: 100vh; display: flex; flex-direction: column; background: #f5f5f5; width: 100%;">
    <AppHeader />
    <main style="flex: 1;">
      <NuxtPage />
    </main>
  </div>
</template>

```

---

## app/components/AppHeader.vue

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
        <span v-if="user">Welcome, {{ user.username }}!</span>
        <span v-else>Not logged in</span>
        <button v-if="user" @click="handleLogout" class="btn-logout">Logout</button>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
const posthog = usePostHog()
const auth = useAuth()
const user = computed(() => auth.user.value)

const handleLogout = async () => {
  // Only capture logout and reset PostHog when logging out of an authenticated session.
  if (!user.value) return
  posthog?.capture('user_logged_out')
  posthog?.reset()
  auth.logout()
  await navigateTo('/')
}
</script>

```

---

## app/composables/useAuth.ts

```ts
interface User {
  id: string
  username: string
  burritoConsiderations: number
}

const STORAGE_KEY = 'currentUser'
const users: Map<string, User> = new Map()
let restoredUserId: string | null = null

function readStoredUser(): User | null {
  if (!import.meta.client) return null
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

export function useAuth() {
  const user = useState<User | null>('auth-user', () => readStoredUser())

  // Restore persisted user state on the client after SSR hydration and re-identify with the stable user ID.
  if (import.meta.client) {
    if (!user.value) {
      const stored = readStoredUser()
      if (stored) {
        user.value = stored
        users.set(stored.username, stored)
      }
    }
    if (user.value?.id && restoredUserId !== user.value.id) {
      restoredUserId = user.value.id
      usePostHog()?.identify(user.value.id, { username: user.value.username })
    }
  }

  const login = async (username: string, password: string): Promise<boolean> => {
    const trimmedUsername = username.trim()
    // Reject empty credentials before calling the API or identifying a user.
    if (!trimmedUsername || !password) {
      return false
    }

    try {
      const response = await $fetch<{ success: boolean; user: User }>('/api/auth/login', {
        method: 'POST',
        body: { username: trimmedUsername, password },
      })

      if (response.success && response.user?.id) {
        let localUser = users.get(trimmedUsername)
        if (!localUser) {
          localUser = response.user
          users.set(trimmedUsername, localUser)
        }

        user.value = localUser
        restoredUserId = localUser.id
        if (import.meta.client) {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(localUser))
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
    user.value = null
    restoredUserId = null
    if (import.meta.client) {
      localStorage.removeItem(STORAGE_KEY)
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
      if (import.meta.client) {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(updated))
      }
    }
  }

  const setUser = (newUser: User) => {
    user.value = newUser
    users.set(newUser.username, newUser)
    if (import.meta.client) {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(newUser))
    }
  }

  return {
    user,
    login,
    logout,
    incrementBurritoConsiderations,
    setUser,
  }
}

```

---

## app/composables/usePostHog.ts

```ts
interface PostHogClientLike {
  identify: (distinctId: string, properties?: Record<string, unknown>) => void
  capture: (event: string, properties?: Record<string, unknown>) => void
  captureException: (error: unknown, additionalProperties?: Record<string, unknown>) => void
  reset: () => void
}

// Return the PostHog client when @posthog/nuxt is active, or undefined when the project token is unset.
export function usePostHog(): PostHogClientLike | undefined {
  const nuxtApp = useNuxtApp() as { $posthog?: () => PostHogClientLike }
  return nuxtApp.$posthog?.()
}

```

---

## app/middleware/auth.ts

```ts
export default defineNuxtRouteMiddleware((to, from) => {
  const auth = useAuth()
  const user = auth.user.value

  // If user is not logged in, redirect to home/login page
  if (!user) {
    return navigateTo('/')
  }
})

```

---

## app/pages/burrito.vue

```vue
<template>
  <div class="container">
    <h1>Burrito consideration zone</h1>
    <p>Take a moment to truly consider the potential of burritos.</p>

    <div style="text-align: center">
      <button @click="handleConsideration" class="btn-burrito">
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
definePageMeta({
  middleware: 'auth'
})

const auth = useAuth()
const user = computed(() => auth.user.value)
const posthog = usePostHog()
const hasConsidered = ref(false)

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
      posthog?.capture('burrito_considered', {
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

## app/pages/index.vue

```vue
<template>
  <div class="container">
    <h1 v-if="user">Welcome back, {{ user.username }}!</h1>
    <h1 v-else>Welcome to Burrito Consideration App</h1>

    <div v-if="user">
      <p>You are logged in. Feel free to explore:</p>
      <ul>
        <li>Consider the potential of burritos</li>
        <li>View your profile and statistics</li>
      </ul>
    </div>

    <div v-else>
      <p>Please sign in to begin your burrito journey</p>

      <form @submit.prevent="handleSubmit" class="form" novalidate>
        <div class="form-group">
          <label for="username">Username:</label>
          <input
            id="username"
            v-model="formData.username"
            type="text"
            placeholder="Enter any username"
            :class="{ 'error-input': errors.username }"
            @blur="validateField('username')"
            @input="clearError('username')"
          />
          <p v-if="errors.username" class="field-error">{{ errors.username }}</p>
        </div>

        <div class="form-group">
          <label for="password">Password:</label>
          <input
            id="password"
            v-model="formData.password"
            type="password"
            placeholder="Enter any password"
            :class="{ 'error-input': errors.password }"
            @blur="validateField('password')"
            @input="clearError('password')"
          />
          <p v-if="errors.password" class="field-error">{{ errors.password }}</p>
        </div>

        <p v-if="error" class="error">{{ error }}</p>

        <button type="submit" class="btn-primary" :disabled="isSubmitting">
          {{ isSubmitting ? 'Signing in...' : 'Sign In' }}
        </button>
      </form>

      <p class="note">
        Note: This is a demo app. Use any username and password to sign in.
      </p>
    </div>
  </div>
</template>

<script setup lang="ts">
import { loginSchema, validateForm, type LoginFormData } from '../utils/formValidation'

const auth = useAuth()
const user = computed(() => auth.user.value)

const posthog = usePostHog()

const formData = reactive<LoginFormData>({
  username: '',
  password: '',
})

const errors = reactive<Partial<Record<keyof LoginFormData, string>>>({})
const error = ref('')
const isSubmitting = ref(false)

const validateField = (field: keyof LoginFormData) => {
  const fieldSchema = loginSchema.shape[field]
  if (!fieldSchema) return

  const result = fieldSchema.safeParse(formData[field])
  if (!result.success) {
    errors[field] = result.error.errors[0]?.message || 'Invalid value'
  } else {
    delete errors[field]
  }
}

const clearError = (field: keyof LoginFormData) => {
  delete errors[field]
}

const handleSubmit = async () => {
  // Clear previous errors
  error.value = ''
  Object.keys(errors).forEach((key) => {
    delete errors[key as keyof LoginFormData]
  })

  // Validate entire form
  const validation = validateForm(loginSchema, formData)
  if (!validation.success) {
    Object.assign(errors, validation.errors)
    return
  }

  isSubmitting.value = true

  try {
    const trimmedUsername = formData.username.trim()
    // Reject blank credentials before calling login, identify, or capture.
    if (!trimmedUsername || !formData.password) {
      error.value = 'Please provide both username and password.'
      return
    }

    const success = await auth.login(trimmedUsername, formData.password)
    if (success && auth.user.value?.id) {
      // Identify with the stable user ID and keep username in person properties.
      posthog?.identify(auth.user.value.id, { username: auth.user.value.username })

      // Capture login event
      posthog?.capture('user_logged_in')
      formData.username = ''
      formData.password = ''
      await navigateTo('/')
    } else {
      error.value = 'Login failed. Please check your credentials and try again.'
    }
  } catch (err) {
    console.error('Login failed:', err)
    error.value = 'An error occurred during login. Please try again.'
  } finally {
    isSubmitting.value = false
  }
}
</script>

```

---

## app/pages/profile.vue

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
      <p v-if="user?.burritoConsiderations === 0">
        You haven't considered any burritos yet. Visit the Burrito Consideration page to start!
      </p>
      <p v-else-if="user?.burritoConsiderations === 1">
        You've considered the burrito potential once. Keep going!
      </p>
      <p v-else-if="user && user.burritoConsiderations < 5">
        You're getting the hang of burrito consideration!
      </p>
      <p v-else-if="user && user.burritoConsiderations < 10">
        You're becoming a burrito consideration expert!
      </p>
      <p v-else>You are a true burrito consideration master! 🌯</p>
    </div>
  </div>
</template>

<script setup lang="ts">
definePageMeta({
  middleware: 'auth'
})

const auth = useAuth()
const user = computed(() => auth.user.value)
const posthog = usePostHog()

const triggerTestError = () => {
  try {
    throw new Error('Test error for PostHog error tracking')
  } catch (err) {
    console.error('Captured error:', err)
    posthog?.captureException(err)
  }
}
</script>

```

---

## app/plugins/posthog-check.client.ts

```ts
export default defineNuxtPlugin(() => {
  const runtimeConfig = useRuntimeConfig()
  const rawKey = runtimeConfig.public.posthog?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  // Log an error in the browser console during development when the token is missing instead of initializing with an empty key.
  if (!publicKey && import.meta.dev) {
    console.error(
      'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
    )
  }
})

```

---

## app/utils/formValidation.ts

```ts
import { z } from 'zod'

export const loginSchema = z.object({
  username: z
    .string()
    .min(1, 'Username is required')
    .min(3, 'Username must be at least 3 characters')
    .max(50, 'Username must be less than 50 characters'),
  password: z
    .string()
    .min(1, 'Password is required')
    .min(3, 'Password must be at least 3 characters'),
})

export type LoginFormData = z.infer<typeof loginSchema>

export function validateForm<T>(schema: z.ZodSchema<T>, data: unknown): {
  success: boolean
  data?: T
  errors?: Record<string, string>
} {
  const result = schema.safeParse(data)

  if (result.success) {
    return { success: true, data: result.data }
  }

  const errors: Record<string, string> = {}
  result.error.errors.forEach((error) => {
    const path = error.path.join('.')
    errors[path] = error.message
  })

  return { success: false, errors }
}

```

---

## nuxt.config.ts

```ts
import { fileURLToPath } from 'node:url'
import { resolve, dirname } from 'node:path'
import type {} from '@posthog/nuxt'

const __filename = fileURLToPath(import.meta.url)
const __dirname = dirname(__filename)

// Read PostHog keys without empty-string fallbacks so unset variables never initialize a client with a blank token.
const rawPosthogToken = process.env.NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN
const posthogToken = rawPosthogToken?.trim() ? rawPosthogToken.trim() : undefined
const posthogHost = process.env.NUXT_PUBLIC_POSTHOG_HOST?.trim() || 'https://us.i.posthog.com'
const rawProjectId = process.env.PROJECT_ID
const posthogProjectId = rawProjectId?.trim() ? rawProjectId.trim() : undefined
const rawPersonalApiKey = process.env.PERSONAL_API_KEY
const posthogPersonalApiKey = rawPersonalApiKey?.trim() ? rawPersonalApiKey.trim() : undefined

if (!posthogToken && process.env.NODE_ENV !== 'production') {
  console.warn('NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured')
}

// https://nuxt.com/docs/api/configuration/nuxt-config
export default defineNuxtConfig({
  compatibilityDate: '2025-07-15',
  devtools: { enabled: true },
  css: [resolve(__dirname, 'assets/css/main.css')],
  // Only load @posthog/nuxt when the project token is configured so the module never boots with an empty publicKey.
  modules: posthogToken ? ['@posthog/nuxt'] : [],
  hooks: {
    'imports:extend'(imports) {
      if (!posthogToken) return
      for (let i = imports.length - 1; i >= 0; i--) {
        if (imports[i]?.name === 'usePostHog' && imports[i]?.from?.includes('/app/composables/usePostHog')) {
          imports.splice(i, 1)
        }
      }
    },
  },
  runtimeConfig: {
    public: {
      posthog: {
        publicKey: posthogToken,
        host: posthogHost,
      },
    },
  },
  ...(posthogToken
    ? {
        posthogConfig: {
          publicKey: posthogToken,
          host: posthogHost,
          clientConfig: {
            api_host: '/burrito-relay',
            ui_host: posthogHost.includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
            defaults: '2026-08-30',
            capture_exceptions: true,
            tracing_headers: ['localhost', 'yourdomain.com'],
          },
          serverConfig: {
            enableExceptionAutocapture: true,
          },
          // Only enable sourcemap uploads when both PERSONAL_API_KEY and PROJECT_ID are configured.
          ...(posthogPersonalApiKey && posthogProjectId
            ? {
                sourcemaps: {
                  enabled: true,
                  projectId: posthogProjectId,
                  personalApiKey: posthogPersonalApiKey,
                  releaseName: 'my-application',
                  releaseVersion: '1.0.0',
                },
              }
            : {}),
        },
      }
    : {}),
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
import { useServerPostHog } from '../../utils/posthog'
import { getOrCreateUser, users } from '../../utils/users'

export default defineEventHandler(async (event) => {
  const body = await readBody<{ username: string; password: string }>(event)
  const { username, password } = body || {}
  const trimmedUsername = typeof username === 'string' ? username.trim() : ''

  // Reject missing credentials early so login never creates or tracks a blank user identity.
  if (!trimmedUsername || !password) {
    throw createError({
      statusCode: 400,
      message: 'Username and password required',
    })
  }

  const isNewUser = !users.has(trimmedUsername)
  const user = getOrCreateUser(trimmedUsername)

  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  // Only capture when x-posthog-distinct-id is present, never falling back to user.id when tracing headers are absent.
  if (posthog && distinctId) {
    posthog.capture({
      distinctId,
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

  return {
    success: true,
    user,
  }
})

```

---

## server/api/burrito/consider.post.ts

```ts
import { useServerPostHog } from '../../utils/posthog'
import { users, incrementBurritoConsiderations } from '../../utils/users'

export default defineEventHandler(async (event) => {
  const body = await readBody<{ username: string }>(event)
  const trimmedUsername = typeof body?.username === 'string' ? body.username.trim() : ''

  if (!trimmedUsername) {
    throw createError({
      statusCode: 400,
      message: 'Username required',
    })
  }

  if (!users.has(trimmedUsername)) {
    throw createError({
      statusCode: 404,
      message: 'User not found',
    })
  }

  // Increment burrito considerations (fake, in-memory)
  const user = incrementBurritoConsiderations(trimmedUsername)

  const sessionId = getHeader(event, 'x-posthog-session-id')?.trim()
  const distinctId = getHeader(event, 'x-posthog-distinct-id')?.trim()
  const posthog = useServerPostHog()

  // Only capture when x-posthog-distinct-id is present, never falling back to user.id when tracing headers are absent.
  if (posthog && distinctId) {
    posthog.capture({
      distinctId,
      event: 'burrito_considered',
      properties: {
        $session_id: sessionId || undefined,
        total_considerations: user.burritoConsiderations,
        source: 'api',
      },
    })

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

let client: PostHog | null = null
let hasWarnedMissingToken = false

export function useServerPostHog(): PostHog | null {
  const config = useRuntimeConfig()
  const posthogConfig = config.public.posthog
  const rawKey = posthogConfig?.publicKey
  const publicKey = typeof rawKey === 'string' && rawKey.trim() ? rawKey.trim() : undefined

  // Return null when the project token is missing instead of constructing PostHog with an empty key or disabled flag.
  if (!publicKey) {
    if (process.env.NODE_ENV !== 'production' && !hasWarnedMissingToken) {
      hasWarnedMissingToken = true
      console.warn(
        'NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once NUXT_PUBLIC_POSTHOG_PROJECT_TOKEN is configured',
      )
    }
    return null
  }

  if (!client) {
    client = new PostHog(publicKey, {
      host: posthogConfig?.host || 'https://us.i.posthog.com',
      flushAt: 1,
      flushInterval: 0,
      requestTimeout: 2000,
      fetchRetryCount: 0,
      enableExceptionAutocapture: true,
    })
  }
  return client
}

```

---

## server/utils/users.ts

```ts
// Shared in-memory storage for users (fake, no database)
export const users = new Map<string, { id: string; username: string; burritoConsiderations: number }>()

export function getOrCreateUser(username: string): { id: string; username: string; burritoConsiderations: number } {
  let user = users.get(username)
  
  if (!user) {
    user = { id: crypto.randomUUID(), username, burritoConsiderations: 0 }
    users.set(username, user)
  }
  
  return user
}

export function incrementBurritoConsiderations(username: string): { id: string; username: string; burritoConsiderations: number } {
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

