# PostHog docusaurus Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/docusaurus

---

## README.md

# PostHog Docusaurus example

A minimal [Docusaurus](https://docusaurus.io) 3 site that uses the [`posthog-docusaurus`](https://github.com/PostHog/posthog-docusaurus) plugin to add PostHog analytics, session replay, feature flags and error tracking.

## Features

- **Product analytics**: pageviews, autocapture and a custom `burrito_considered` event
- **Session replay**: recordings start with the plugin's posthog-js snippet
- **Feature flags**: `isFeatureEnabled()` gates a tip in the demo page
- **Error tracking**: `captureException()` from a try/catch
- **User identification**: a demo sign-in that persists session state, calls `identify()` on sign-in and reload, and captures `user_logged_out` before `reset()` on sign-out

## Getting started

### 1. Install dependencies

```bash
pnpm install
# or
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your PostHog project token:

```bash
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com
```

Get your project token from your [PostHog project settings](https://app.posthog.com/project/settings). Use `https://eu.i.posthog.com` as the host for an EU Cloud project.

If the token is missing, the site still builds and runs. `docusaurus.config.ts` skips registering the plugin, logs a warning outside production during the Node build, and loads `src/posthog-client.ts` in development so the browser console logs a missing-token error.

### 3. Run the site

```bash
pnpm start   # http://localhost:3000
pnpm build && pnpm serve
```

## Project structure

```
.
├── docusaurus.config.ts    # Registers posthog-docusaurus when POSTHOG_PROJECT_TOKEN is set
├── sidebars.ts
├── docs/
│   └── intro.md
└── src/
    ├── pages/
    │   └── burrito.tsx     # Demo page with identify, session restore, custom event, feature flag, error capture
    ├── posthog-client.ts   # Logs browser console.error in dev when POSTHOG_PROJECT_TOKEN is missing
    └── posthog.d.ts        # Types for window.posthog
```

## Key integration points

### Plugin setup (docusaurus.config.ts)

```typescript
const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()
const host = process.env.POSTHOG_HOST || "https://us.i.posthog.com"

plugins: [
  ...(token
    ? [
        [
          "posthog-docusaurus",
          {
            apiKey: token,
            appUrl: host,
            enableInDevelopment: true,
            defaults: "2026-08-30",
            capture_pageview: false,
          },
        ],
      ]
    : []),
]
```

The plugin injects the posthog-js snippet into the page head and exposes the client as `window.posthog`. Any option besides `apiKey`, `appUrl` and `enableInDevelopment` is passed through to `posthog.init()`, so `defaults` goes there. Options go through `JSON.stringify()`, so functions such as `before_send` are not supported. The plugin captures its own `$pageview` on every route change, including the first page load, so `capture_pageview: false` stops the SDK from sending a second one.

The plugin throws when `apiKey` is empty, which is why the config only registers it when a token is set instead of passing a placeholder value. It only loads PostHog in production builds unless `enableInDevelopment` is `true`. The token is read at build time and ends up in the generated HTML, which is expected for a project token.

### Identify, capture and reset (src/pages/burrito.tsx)

```typescript
window.posthog?.identify(getUserId(trimmed), { username: trimmed })
window.posthog?.capture("user_logged_in", { login_method: "username" })

window.posthog?.capture("burrito_considered", { total_considerations: nextCount })

// On sign-out from an authenticated session, capture before reset()
window.posthog?.capture("user_logged_out")
window.posthog?.reset()
```

Identify with your own stable user id (a primary key or UUID, never a username or email) on sign-in and when restoring a saved session on reload. Keep PII like `username` in `identify()` person properties rather than `capture()` event properties, and capture `user_logged_out` before calling `reset()` on sign-out.

### Feature flags and error capture

```typescript
window.posthog?.isFeatureEnabled("burrito-tip")

window.posthog?.captureException(err)
```

## Reverse proxy

The site is static, so there is no server code to host a proxy. To keep events from being blocked, use PostHog's [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy), set `POSTHOG_HOST` to your proxy domain, and pass `ui_host` (`https://us.posthog.com` or `https://eu.posthog.com`) in the `posthog-docusaurus` plugin options so toolbar links keep pointing at PostHog.

## Learn more

- [PostHog Docusaurus docs](https://posthog.com/docs/libraries/docusaurus)
- [Docusaurus docs](https://docusaurus.io/docs)

---

## .env.example

```example
# Get your PostHog project token from: https://app.posthog.com/project/settings
POSTHOG_PROJECT_TOKEN=
# Ingestion host: https://us.i.posthog.com or https://eu.i.posthog.com
POSTHOG_HOST=https://us.i.posthog.com

```

---

## docs/intro.md

---
slug: /
---

# Burrito docs

A small Docusaurus site tracked by PostHog. Every page view is captured, along with clicks and session replays.

Try the [burrito demo](/burrito) for identify, custom events, feature flags and error capture.

---

## docusaurus.config.ts

```ts
import dotenv from "dotenv"
import type { Config } from "@docusaurus/types"
import type * as Preset from "@docusaurus/preset-classic"

dotenv.config({ quiet: true })

// Leave missing tokens unset rather than passing a default or placeholder key to posthog-docusaurus.
const token = process.env.POSTHOG_PROJECT_TOKEN?.trim()
const host = process.env.POSTHOG_HOST || "https://us.i.posthog.com"

const globalWarnState = globalThis as typeof globalThis & {
  __posthogMissingTokenWarned?: boolean
}

if (!token && process.env.NODE_ENV !== "production" && !globalWarnState.__posthogMissingTokenWarned) {
  globalWarnState.__posthogMissingTokenWarned = true
  console.warn(
    "POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured"
  )
}

const config: Config = {
  title: "Burrito docs",
  url: "https://example.com",
  baseUrl: "/",
  onBrokenLinks: "throw",

  // In development builds without a token, load a client module so the browser console also surfaces the missing-token error.
  clientModules: !token && process.env.NODE_ENV !== "production" ? ["./src/posthog-client.ts"] : [],

  presets: [
    [
      "classic",
      {
        docs: { routeBasePath: "/", sidebarPath: "./sidebars.ts" },
        blog: false,
      } satisfies Preset.Options,
    ],
  ],

  plugins: [
    // posthog-docusaurus throws without an apiKey, so skip registering it instead of passing a placeholder token.
    ...(token
      ? [
          [
            "posthog-docusaurus",
            {
              apiKey: token,
              appUrl: host,
              // Load PostHog during `docusaurus start` too
              enableInDevelopment: true,
              // Extra options are passed through to posthog.init()
              defaults: "2026-08-30",
              // The plugin captures a $pageview on every route change, including the first
              capture_pageview: false,
            },
          ] as [string, Record<string, unknown>],
        ]
      : []),
  ],

  themeConfig: {
    navbar: {
      title: "Burrito docs",
      items: [{ to: "/burrito", label: "Burrito demo", position: "left" }],
    },
  } satisfies Preset.ThemeConfig,
}

export default config

```

---

## sidebars.ts

```ts
import type { SidebarsConfig } from "@docusaurus/plugin-content-docs"

const sidebars: SidebarsConfig = {
  docs: [{ type: "autogenerated", dirName: "." }],
}

export default sidebars

```

---

## src/pages/burrito.tsx

```tsx
import React, { useEffect, useState } from "react"
import Layout from "@theme/Layout"

// Stands in for your auth system, giving each username a stable UUID like a database primary key.
// Identify with that id, never with the username or email.
function getUserId(username: string): string {
  const key = `demo-user-id:${username}`
  const existing = window.localStorage.getItem(key)
  if (existing) return existing
  const id = crypto.randomUUID()
  window.localStorage.setItem(key, id)
  return id
}

export default function Burrito(): React.JSX.Element {
  const [username, setUsername] = useState("")
  const [user, setUser] = useState<string | null>(null)
  const [considerations, setConsiderations] = useState(0)
  const [showTip, setShowTip] = useState(false)

  useEffect(() => {
    const stored = window.localStorage.getItem("currentUser")?.trim()
    // Skip session restore and identify when no signed-in user is stored in localStorage.
    if (!stored) return

    setUser(stored)
    window.posthog?.identify(getUserId(stored), { username: stored })
  }, [])

  const handleLogin = (e: React.FormEvent) => {
    e.preventDefault()
    const trimmed = username.trim()
    // Reject blank usernames so we never call identify or capture login without a valid user identity.
    if (!trimmed) return

    window.localStorage.setItem("currentUser", trimmed)
    window.posthog?.identify(getUserId(trimmed), { username: trimmed })
    window.posthog?.capture("user_logged_in", { login_method: "username" })
    setUser(trimmed)
    setUsername("")
  }

  const handleLogout = () => {
    // Only capture logout and reset PostHog when signing out of an authenticated session.
    if (!user) return

    window.posthog?.capture("user_logged_out")
    window.posthog?.reset()
    window.localStorage.removeItem("currentUser")
    setUser(null)
    setConsiderations(0)
    setShowTip(false)
  }

  const handleConsider = () => {
    if (!user) return

    const nextCount = considerations + 1
    // Send only non-PII event metadata in capture() properties.
    window.posthog?.capture("burrito_considered", {
      total_considerations: nextCount,
    })
    setConsiderations(nextCount)
    setShowTip(window.posthog?.isFeatureEnabled("burrito-tip") === true)
  }

  const handleError = () => {
    try {
      throw new Error("Demo burrito error")
    } catch (err) {
      window.posthog?.captureException(err)
    }
  }

  return (
    <Layout title="Burrito demo">
      <main className="container margin-vert--lg">
        {user ? (
          <>
            <h1>Welcome, {user}</h1>
            <p>Burritos considered: {considerations}</p>
            {showTip && <p>Tip: consider the beans.</p>}
            <button className="button button--primary margin-right--sm" onClick={handleConsider}>
              Consider a burrito
            </button>
            <button className="button button--secondary margin-right--sm" onClick={handleError}>
              Trigger a test error
            </button>
            <button className="button button--link" onClick={handleLogout}>
              Sign out
            </button>
          </>
        ) : (
          <>
            <h1>Burrito demo</h1>
            <form onSubmit={handleLogin}>
              <label htmlFor="username">Username</label>{" "}
              <input id="username" value={username} onChange={(e) => setUsername(e.target.value)} />{" "}
              <button className="button button--primary" type="submit">
                Sign in
              </button>
            </form>
          </>
        )}
      </main>
    </Layout>
  )
}

```

---

## src/posthog-client.ts

```ts
// Log a browser console error in development when POSTHOG_PROJECT_TOKEN is missing and posthog-docusaurus was skipped.
if (typeof window !== "undefined" && process.env.NODE_ENV === "development") {
  console.error(
    "POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured"
  )
}

```

---

## src/posthog.d.ts

```ts
// posthog-docusaurus loads posthog-js with a script snippet and exposes it as window.posthog
interface PostHogSnippet {
  identify(distinctId: string, personProperties?: Record<string, unknown>): void
  capture(event: string, properties?: Record<string, unknown>): void
  captureException(error: unknown): void
  isFeatureEnabled(key: string): boolean | undefined
  reset(): void
}

interface Window {
  posthog?: PostHogSnippet
}

```

---

