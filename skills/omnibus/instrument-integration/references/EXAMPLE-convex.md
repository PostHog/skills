# PostHog convex Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/convex

---

## README.md

# PostHog Convex example

A [Convex](https://www.convex.dev) example showing PostHog product analytics, user identification, feature flags, and error tracking from inside Convex functions with the `@posthog/convex` component, plus a small React + Vite frontend that uses `posthog-js` with the same ids.

## Features

- **Product analytics**: capture a custom event (`burrito_considered`) from a mutation
- **User identification**: identify with the same stable UUID in the browser (on login and session restore) and in Convex, while signed-out visitors use a per-visit random id and send personless events
- **Feature flags**: evaluate a flag from an action with `evaluateFlag()`
- **Error tracking**: report a handled error with `captureException()`
- **No flushing**: the component schedules each send with `ctx.scheduler.runAfter`, so nothing needs to be flushed or shut down

## Getting started

### 1. Install dependencies

```bash
pnpm install
```

To add the component to your own Convex app (requires Convex 1.39 or newer):

```bash
pnpm add @posthog/convex
```

### 2. Configure environment variables

The Convex functions read PostHog config from the Convex deployment. `convex/convex.config.ts` declares `POSTHOG_PROJECT_TOKEN` as optional so deployments without PostHog configured still run and drop events cleanly. Set your credentials on the deployment:

```bash
npx convex env set POSTHOG_PROJECT_TOKEN <your_project_token>
npx convex env set POSTHOG_HOST https://us.i.posthog.com
```

Use `https://eu.i.posthog.com` for EU Cloud. To evaluate flags locally in queries, also set `POSTHOG_PERSONAL_API_KEY` to a secret API key.

The frontend reads its config from `.env.local` (see `.env.example`):

```bash
cp .env.example .env.local
```

Set `VITE_POSTHOG_PROJECT_TOKEN` in `.env.local`. When it is unset, `src/main.tsx` skips `posthog.init` and `<PostHogProvider>`, and logs an error in development. `npx convex dev` writes `VITE_CONVEX_URL` to `.env.local`.

### 3. Run the app

```bash
npx convex dev   # in one terminal: deploys functions and refreshes convex/_generated
pnpm dev         # in another terminal: starts the Vite frontend
```

Check types and the production build:

```bash
pnpm typecheck
pnpm build
```

## Project structure

```
convex/
├── convex.config.ts   # Registers the PostHog component and forwards its env vars
├── posthog.ts         # The PostHog client shared by all functions
├── burrito.ts         # Mutations and actions: login, events, flags, error tracking
└── tsconfig.json
src/
├── main.tsx           # Conditional posthog-js init and providers
└── App.tsx            # Login, session restore, burrito, dashboard, and profile actions
```

## Key integration points

### Register the component (convex/convex.config.ts)

Forward the credentials from the app down to the component, keeping `POSTHOG_PROJECT_TOKEN` optional rather than supplying a placeholder key.

```ts
const app = defineApp({
    env: {
        POSTHOG_PROJECT_TOKEN: v.optional(v.string()),
        POSTHOG_HOST: v.optional(v.string()),
    },
})

app.use(posthog, {
    env: {
        POSTHOG_PROJECT_TOKEN: app.env.POSTHOG_PROJECT_TOKEN,
        POSTHOG_HOST: app.env.POSTHOG_HOST,
    },
})
```

### Client (convex/posthog.ts)

```ts
export const posthog = new PostHog(components.posthog)
```

### User identification (convex/burrito.ts and src/App.tsx)

Use your app's stable user UUID as `distinctId` and pass email in person properties. On login, Convex calls `posthog.identify(ctx, ...)` and the browser calls `posthog?.identify(userId, { email })`. The browser also persists the session and calls `posthog?.identify(...)` on page reload so frontend and backend events stay on one person, and captures `user_logged_out` before `posthog?.reset()` on logout.

```ts
await posthog.identify(ctx, {
    distinctId: userId,
    properties: { email },
})
```

The demo has no auth provider, so the client passes its user id. In a real app, resolve the id on the server (for example with `ctx.auth`).

### Signed-out visitors (convex/burrito.ts)

`resolveVisitor(args)` checks for a trimmed `userId` first, then a per-visit `anonymousId` with `$process_person_profile: false` so PostHog creates no person profile. When both are blank, it returns `null` and skips PostHog calls rather than falling back to a shared `anonymous` string.

```ts
const visitor = resolveVisitor(args)
if (!visitor) return
```

### Event tracking (convex/burrito.ts)

`capture` works in mutations and actions and returns immediately. The send is rolled back if the mutation throws.

```ts
const visitor = resolveVisitor(args)
if (!visitor) return

await posthog.capture(ctx, {
    distinctId: visitor.distinctId,
    event: "burrito_considered",
    properties: {
        total_considerations: args.totalConsiderations,
        ...visitor.properties,
    },
})
```

### Feature flags (convex/burrito.ts)

Remote evaluation works in actions without a personal API key. Errors are caught so PostHog never fails the action.

```ts
const visitor = resolveVisitor(args)
if (!visitor) return { showNewFeature: false }

const enabled = await posthog.evaluateFlag(ctx, {
    key: "new-dashboard-feature",
    distinctId: visitor.distinctId,
})
```

### Error tracking (convex/burrito.ts)

```ts
const visitor = resolveVisitor(args)
if (visitor) {
    await posthog.captureException(ctx, {
        error,
        distinctId: visitor.distinctId,
        additionalProperties: visitor.properties,
    })
}
```

To forward every uncaught exception without wrapping call sites, configure Convex's [PostHog exception reporting](https://docs.convex.dev/production/integrations/exception-reporting) in the dashboard.

## Reverse proxy

The Convex functions send events from the server, so they do not need a reverse proxy. For the `posthog-js` frontend, see the [managed reverse proxy guide](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy.md).

## Learn more

- [PostHog Convex docs](https://posthog.com/docs/libraries/convex.md)
- [`@posthog/convex` README](https://github.com/PostHog/posthog-js/tree/main/packages/convex)

---

## .env.example

```example
# Frontend (posthog-js). Vite exposes only variables prefixed with VITE_.
VITE_POSTHOG_PROJECT_TOKEN=
VITE_POSTHOG_HOST=https://us.i.posthog.com

# Convex functions read their PostHog config from the Convex deployment, not from this file:
#   npx convex env set POSTHOG_PROJECT_TOKEN <your_project_token>
#   npx convex env set POSTHOG_HOST https://us.i.posthog.com
# VITE_CONVEX_URL is written to .env.local by `npx convex dev`.

```

---

## convex/burrito.ts

```ts
import { action, mutation } from "./_generated/server"
import { v } from "convex/values"
import { posthog } from "./posthog"

// The demo has no auth provider, so the client passes its user id. In a real
// app, resolve the user id on the server (for example with ctx.auth) and use
// that as the distinctId.
const visitorArgs = {
    userId: v.optional(v.string()),
    anonymousId: v.optional(v.string()),
    sessionId: v.optional(v.string()),
}

// Resolve an authenticated user id first, or a per-visit anonymous id with
// person profile creation disabled. Return null and omit analytics calls when
// both are missing instead of falling back to a shared literal like anonymous.
function resolveVisitor(args: { userId?: string; anonymousId?: string; sessionId?: string }): {
    distinctId: string
    properties: Record<string, unknown>
} | null {
    const sessionId = args.sessionId?.trim()
    const sessionProps = sessionId ? { $session_id: sessionId } : {}

    const userId = args.userId?.trim()
    if (userId) {
        return {
            distinctId: userId,
            properties: sessionProps,
        }
    }

    const anonymousId = args.anonymousId?.trim()
    if (anonymousId) {
        return {
            distinctId: anonymousId,
            properties: {
                $process_person_profile: false,
                ...sessionProps,
            },
        }
    }

    return null
}

export const login = mutation({
    args: { userId: v.string(), email: v.string(), sessionId: v.optional(v.string()) },
    handler: async (ctx, args) => {
        // Skip identify and capture when user identity is blank rather than
        // inventing a fallback distinctId.
        const userId = args.userId.trim()
        const email = args.email.trim()
        if (!userId || !email) return

        const sessionId = args.sessionId?.trim()

        await posthog.identify(ctx, {
            distinctId: userId,
            properties: { email },
        })

        await posthog.capture(ctx, {
            distinctId: userId,
            event: "user_logged_in",
            properties: {
                login_method: "email",
                ...(sessionId ? { $session_id: sessionId } : {}),
            },
        })
    },
})

export const considerBurrito = mutation({
    args: { ...visitorArgs, totalConsiderations: v.number() },
    handler: async (ctx, args) => {
        const visitor = resolveVisitor(args)
        if (!visitor) return

        await posthog.capture(ctx, {
            distinctId: visitor.distinctId,
            event: "burrito_considered",
            properties: {
                total_considerations: args.totalConsiderations,
                ...visitor.properties,
            },
        })
    },
})

// Remote evaluation runs in an action and needs no personal API key. Queries
// can use the local getFeatureFlag() once POSTHOG_PERSONAL_API_KEY is set.
export const dashboard = action({
    args: visitorArgs,
    handler: async (ctx, args) => {
        const visitor = resolveVisitor(args)
        if (!visitor) return { showNewFeature: false }

        try {
            const enabled = await posthog.evaluateFlag(ctx, {
                key: "new-dashboard-feature",
                distinctId: visitor.distinctId,
            })
            return { showNewFeature: Boolean(enabled) }
        } catch (error) {
            console.warn("Feature flag evaluation failed", error)
            return { showNewFeature: false }
        }
    },
})

export const profile = action({
    args: visitorArgs,
    handler: async (ctx, args) => {
        try {
            throw new Error("Profile data is unavailable")
        } catch (error) {
            const visitor = resolveVisitor(args)
            if (visitor) {
                await posthog.captureException(ctx, {
                    error,
                    distinctId: visitor.distinctId,
                    additionalProperties: visitor.properties,
                })
            }
            return { message: "Profile data is unavailable. The error was reported." }
        }
    },
})

```

---

## convex/convex.config.ts

```ts
import { defineApp } from "convex/server"
import { v } from "convex/values"
import posthog from "@posthog/convex/convex.config.js"

// Declare POSTHOG_PROJECT_TOKEN as optional instead of supplying a placeholder
// string, so deployments without PostHog configured still run and drop events cleanly.
const app = defineApp({
    env: {
        POSTHOG_PROJECT_TOKEN: v.optional(v.string()),
        POSTHOG_HOST: v.optional(v.string()),
        POSTHOG_PERSONAL_API_KEY: v.optional(v.string()),
        POSTHOG_FLAGS_POLLING_INTERVAL_SECONDS: v.optional(v.string()),
    },
})

app.use(posthog, {
    env: {
        POSTHOG_PROJECT_TOKEN: app.env.POSTHOG_PROJECT_TOKEN,
        POSTHOG_HOST: app.env.POSTHOG_HOST,
        POSTHOG_PERSONAL_API_KEY: app.env.POSTHOG_PERSONAL_API_KEY,
        POSTHOG_FLAGS_POLLING_INTERVAL_SECONDS: app.env.POSTHOG_FLAGS_POLLING_INTERVAL_SECONDS,
    },
})

export default app

```

---

## convex/posthog.ts

```ts
import { PostHog } from "@posthog/convex"
import { components } from "./_generated/api"

// Credentials live on the component (see convex.config.ts), so the client only
// needs the component reference. Convex functions are short-lived isolates, so
// there is nothing to flush or shut down.
export const posthog = new PostHog(components.posthog)

```

---

## index.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>PostHog Convex example</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>

```

---

## src/App.tsx

```tsx
import { useEffect, useState } from "react"
import { useAction, useMutation } from "convex/react"
import { usePostHog } from "@posthog/react"
import { api } from "../convex/_generated/api"

const VISIT_ID_KEY = "demo-visit-id"
const SESSION_USER_KEY = "demo-current-user"

interface StoredUser {
    userId: string
    email: string
    burritoConsiderations: number
}

// Keep a stable per-visit UUID in sessionStorage when posthog-js is not
// configured, so Convex functions never receive undefined or a shared string.
function getOrCreateVisitId(): string {
    let id = sessionStorage.getItem(VISIT_ID_KEY)
    if (!id) {
        id = crypto.randomUUID()
        sessionStorage.setItem(VISIT_ID_KEY, id)
    }
    return id
}

function getOrCreateUserId(email: string): string {
    const key = `demo-user-id:${email.toLowerCase()}`
    let id = localStorage.getItem(key)
    if (!id) {
        id = crypto.randomUUID()
        localStorage.setItem(key, id)
    }
    return id
}

function loadStoredUser(): StoredUser | null {
    try {
        const raw = localStorage.getItem(SESSION_USER_KEY)
        if (!raw) return null
        const parsed = JSON.parse(raw) as Partial<StoredUser>
        if (typeof parsed.userId === "string" && parsed.userId && typeof parsed.email === "string" && parsed.email) {
            return {
                userId: parsed.userId,
                email: parsed.email,
                burritoConsiderations: typeof parsed.burritoConsiderations === "number" ? parsed.burritoConsiderations : 0,
            }
        }
    } catch {
        // Ignore malformed localStorage entries.
    }
    return null
}

export default function App() {
    const rawPostHog = usePostHog()
    const posthog = rawPostHog?.__loaded ? rawPostHog : undefined

    const login = useMutation(api.burrito.login)
    const considerBurrito = useMutation(api.burrito.considerBurrito)
    const dashboard = useAction(api.burrito.dashboard)
    const profile = useAction(api.burrito.profile)

    const [sessionUser, setSessionUser] = useState<StoredUser | null>(() => loadStoredUser())
    const [count, setCount] = useState<number>(() => loadStoredUser()?.burritoConsiderations ?? 0)
    const [message, setMessage] = useState("")

    // Re-identify on page reload when a signed-in user session is restored.
    useEffect(() => {
        const stored = loadStoredUser()
        if (stored) {
            posthog?.identify(stored.userId, { email: stored.email })
        }
    }, [posthog])

    // Backend functions identify the visitor with the same id the browser uses.
    const visitor = () => ({
        userId: sessionUser?.userId,
        anonymousId: posthog?.get_distinct_id() || getOrCreateVisitId(),
        sessionId: posthog?.get_session_id() || undefined,
    })

    async function handleLogin(formData: FormData) {
        // Require a non-empty email instead of falling back to a placeholder id,
        // and skip identify and login when identity is missing.
        const email = String(formData.get("email") ?? "").trim()
        if (!email) {
            setMessage("Enter an email address to log in.")
            return
        }

        const userId = getOrCreateUserId(email)
        const nextUser: StoredUser = { userId, email, burritoConsiderations: count }
        localStorage.setItem(SESSION_USER_KEY, JSON.stringify(nextUser))
        setSessionUser(nextUser)

        posthog?.identify(userId, { email })
        await login({ userId, email, sessionId: posthog?.get_session_id() || undefined })
        setMessage("")
    }

    function handleLogout() {
        if (!sessionUser) return
        posthog?.capture("user_logged_out")
        posthog?.reset()
        sessionStorage.removeItem(VISIT_ID_KEY)
        localStorage.removeItem(SESSION_USER_KEY)
        setSessionUser(null)
        setCount(0)
    }

    async function handleBurrito() {
        const next = count + 1
        setCount(next)
        if (sessionUser) {
            const updated: StoredUser = { ...sessionUser, burritoConsiderations: next }
            localStorage.setItem(SESSION_USER_KEY, JSON.stringify(updated))
            setSessionUser(updated)
        }
        await considerBurrito({ ...visitor(), totalConsiderations: next })
        setMessage(`You have considered a burrito ${next} time(s).`)
    }

    async function handleDashboard() {
        const { showNewFeature } = await dashboard(visitor())
        setMessage(showNewFeature ? "You are seeing the new dashboard feature." : "You are seeing the standard dashboard.")
    }

    async function handleProfile() {
        const result = await profile(visitor())
        setMessage(result.message)
    }

    return (
        <main>
            <h1>Burrito app</h1>
            {sessionUser ? (
                <p>
                    Signed in as <strong>{sessionUser.email}</strong> <button onClick={handleLogout}>Log out</button>
                </p>
            ) : (
                <form action={handleLogin}>
                    <label>
                        Email <input name="email" type="email" placeholder="fan@example.com" required />
                    </label>
                    <button>Log in</button>
                </form>
            )}
            <p>
                <button onClick={handleBurrito}>Consider a burrito</button>
                <button onClick={handleDashboard}>Dashboard</button>
                <button onClick={handleProfile}>Profile</button>
            </p>
            <p>{message}</p>
        </main>
    )
}

```

---

## src/main.tsx

```tsx
import { StrictMode } from "react"
import { createRoot } from "react-dom/client"
import posthog from "posthog-js"
import { PostHogProvider } from "@posthog/react"
import { ConvexProvider, ConvexReactClient } from "convex/react"
import App from "./App"

// Leave the client uninitialized and omit PostHogProvider when VITE_POSTHOG_PROJECT_TOKEN is
// unset rather than initializing the SDK with an empty or placeholder key.
const posthogToken = import.meta.env.VITE_POSTHOG_PROJECT_TOKEN?.trim()

if (posthogToken) {
    posthog.init(posthogToken, {
        api_host: import.meta.env.VITE_POSTHOG_HOST || "https://us.i.posthog.com",
        defaults: "2026-08-30",
    })
} else if (import.meta.env.DEV) {
    console.error(
        "VITE_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once VITE_POSTHOG_PROJECT_TOKEN is configured"
    )
}

const convexUrl = import.meta.env.VITE_CONVEX_URL?.trim()
const convex = convexUrl ? new ConvexReactClient(convexUrl) : null

const appTree = convex ? (
    <ConvexProvider client={convex}>
        <App />
    </ConvexProvider>
) : (
    <p>VITE_CONVEX_URL is not set. Run `npx convex dev` to create a deployment.</p>
)

createRoot(document.getElementById("root")!).render(
    <StrictMode>
        {posthogToken ? <PostHogProvider client={posthog}>{appTree}</PostHogProvider> : appTree}
    </StrictMode>
)

```

---

## vite.config.ts

```ts
import { defineConfig } from "vite"
import react from "@vitejs/plugin-react"

export default defineConfig({
    plugins: [react()],
})

```

---

