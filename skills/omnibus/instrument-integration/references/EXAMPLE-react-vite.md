# PostHog react-vite Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/react-vite

---

## README.md

# PostHog React + Vite example

A minimal [React](https://react.dev) application built with [Vite](https://vite.dev), demonstrating PostHog integration with product analytics, session replay, feature flags, and error tracking.

This example uses no client-side router, making it the simplest possible React and PostHog setup.

## Features

- **Product Analytics**: Track user events and behaviors
- **Session Replay**: Record and replay user sessions
- **Feature Flags**: Toggle features with `useFeatureFlagEnabled()`
- **Error Tracking**: Automatic error capture with `PostHogErrorBoundary`
- **User Authentication**: Demo login system with PostHog user identification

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
VITE_PUBLIC_POSTHOG_PROJECT_TOKEN=
VITE_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings).
If the project token is not set, the app skips PostHog initialization and logs an error in development.

### 3. Run the Development Server

```bash
npm run dev
# or
pnpm dev
```

Open [http://localhost:5173](http://localhost:5173) with your browser to see the app.

## Project Structure

```
src/
├── components/
│   └── Header.jsx            # Navigation header with auth state and pageview tracking
├── contexts/
│   └── AuthContext.jsx       # Authentication context with PostHog identification
├── pages/
│   ├── Home.jsx              # Home/Login page
│   ├── Burrito.jsx           # Demo page with event tracking and feature flags
│   └── Profile.jsx           # User profile page
├── main.jsx                  # Entry point with PostHog initialization
├── App.jsx                   # App component with page routing
└── globals.css               # Global styles
```

## Key Integration Points

### Initialization (main.jsx)

```javascript
import posthog from 'posthog-js'
import { PostHogErrorBoundary, PostHogProvider } from '@posthog/react'

// Read the project token without a fallback value. When it is missing, leave the client uninitialized()
// and PostHogProvider rather than initializing the SDK with a placeholder key.
const posthogToken = import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()

if (posthogToken) {
  posthog.init(posthogToken, {
    api_host: import.meta.env.VITE_PUBLIC_POSTHOG_HOST,
    defaults: '2026-08-30',
  })
}

{posthogToken ? (
  <PostHogProvider client={posthog}>
    <PostHogErrorBoundary>{app}</PostHogErrorBoundary>
  </PostHogProvider>
) : (
  app
)}
```

### User identification (AuthContext.jsx, Header.jsx)

Users are identified with a stable UUID (`localUser.id`) on login and when restoring a persisted session from `localStorage` on reload. `username` is sent only as a person property, never as `distinctId` or in `capture()` event properties.

```javascript
posthog?.identify(localUser.id, { username: localUser.username })
posthog?.capture('user_logged_in', { is_new_user: isNewUser })
```

On logout from an active session, capture `user_logged_out` before calling `reset()`:

```javascript
if (user) {
  posthog?.capture('user_logged_out')
  posthog?.reset()
}
```

### Event tracking and feature flags (Burrito.jsx)

```javascript
import { useFeatureFlagEnabled, usePostHog } from '@posthog/react'

const posthog = usePostHog()
const showSpecialBurrito = useFeatureFlagEnabled('special-burrito')

posthog?.capture('burrito_considered', {
  total_considerations: updatedUser.burritoConsiderations,
})
```

### Pageview tracking (Header.jsx)

Without a router, manually capture pageviews on navigation:

```javascript
posthog?.capture('$pageview', { $current_url: `/${target}` })
```

## Reverse proxy

Ad blockers drop requests sent to PostHog's domain, so some events never arrive. A reverse proxy sends events through your own domain instead.

The recommended option is the [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy), which PostHog hosts for you. You create a subdomain in your [organization proxy settings](https://app.posthog.com/settings/organization-proxy) and add a CNAME record at your DNS provider.

If you prefer to run your own, PostHog has guides for [Vercel](https://posthog.com/docs/advanced/proxy/vercel), [Netlify](https://posthog.com/docs/advanced/proxy/netlify) and [Cloudflare](https://posthog.com/docs/advanced/proxy/cloudflare), among others. See [Deploy a reverse proxy](https://posthog.com/docs/advanced/proxy) for the full list.

Once the proxy is live, set `VITE_PUBLIC_POSTHOG_HOST` to the proxy URL, for example `https://yoursubdomain.myapp.com`. Also add `ui_host` to the `posthog.init` options, set to your PostHog app URL (`https://us.posthog.com` or `https://eu.posthog.com`), so the toolbar and links into PostHog keep working.

## Learn More

- [PostHog Documentation](https://posthog.com/docs)
- [PostHog React SDK](https://posthog.com/docs/libraries/react)
- [Vite Documentation](https://vite.dev)

---

## .env.example

```example
VITE_PUBLIC_POSTHOG_PROJECT_TOKEN=
VITE_PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
PROJECT_ID=

```

---

## index.html

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>react-vite</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

```

---

## src/App.jsx

```jsx
import { AuthProvider, useAuth } from './contexts/AuthContext'
import Home from './pages/Home'
import Burrito from './pages/Burrito'
import Profile from './pages/Profile'
import Header from './components/Header'

function AppContent() {
  const { user } = useAuth()

  if (!user) {
    return <Home />
  }

  return <MainApp />
}

function MainApp() {
  const { page } = useAuth()

  return (
    <>
      {page === 'home' && <Home />}
      {page === 'burrito' && <Burrito />}
      {page === 'profile' && <Profile />}
    </>
  )
}

export default function App() {
  return (
    <AuthProvider>
      <Header />
      <main>
        <AppContent />
      </main>
    </AuthProvider>
  )
}

```

---

## src/components/Header.jsx

```jsx
import { useAuth } from '../contexts/AuthContext'
import { usePostHog } from '@posthog/react'

export default function Header() {
  const { user, logout, page, setPage } = useAuth()
  const posthog = usePostHog()

  const handleLogout = () => {
    // Only capture logout without PII and reset PostHog when logging out of an authenticated session.
    if (user) {
      posthog?.capture('user_logged_out')
      posthog?.reset()
    }
    logout()
  }

  const navigate = (target) => {
    setPage(target)
    posthog?.capture('$pageview', { $current_url: `/${target}` })
  }

  return (
    <header className="header">
      <div className="header-container">
        <nav>
          <button onClick={() => navigate('home')} className={page === 'home' ? 'active' : ''}>
            Home
          </button>
          {user && (
            <>
              <button onClick={() => navigate('burrito')} className={page === 'burrito' ? 'active' : ''}>
                Burrito Consideration
              </button>
              <button onClick={() => navigate('profile')} className={page === 'profile' ? 'active' : ''}>
                Profile
              </button>
            </>
          )}
        </nav>
        <div className="user-section">
          {user ? (
            <>
              <span>Welcome, {user.username}!</span>
              <button onClick={handleLogout} className="btn-logout">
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

## src/contexts/AuthContext.jsx

```jsx
import { createContext, useContext, useEffect, useRef, useState } from 'react'
import { usePostHog } from '@posthog/react'

const AuthContext = createContext(undefined)

const CURRENT_USER_KEY = 'currentUser'
const DEMO_USERS_KEY = 'demoUsers'

function isValidStoredUser(value) {
  return (
    Boolean(value) &&
    typeof value === 'object' &&
    typeof value.id === 'string' &&
    value.id.trim().length > 0 &&
    typeof value.username === 'string' &&
    value.username.trim().length > 0 &&
    typeof value.burritoConsiderations === 'number'
  )
}

function readDemoUsers() {
  if (typeof window === 'undefined') return {}
  try {
    const raw = window.localStorage.getItem(DEMO_USERS_KEY)
    if (!raw) return {}
    const parsed = JSON.parse(raw)
    return parsed && typeof parsed === 'object' ? parsed : {}
  } catch {
    return {}
  }
}

function saveDemoUser(user) {
  if (typeof window === 'undefined') return
  const users = readDemoUsers()
  users[user.username] = user
  window.localStorage.setItem(DEMO_USERS_KEY, JSON.stringify(users))
}

function readCurrentUser() {
  if (typeof window === 'undefined') return null
  try {
    const raw = window.localStorage.getItem(CURRENT_USER_KEY)
    if (!raw) return null
    const parsed = JSON.parse(raw)
    if (!isValidStoredUser(parsed)) return null
    return {
      id: parsed.id.trim(),
      username: parsed.username.trim(),
      burritoConsiderations: parsed.burritoConsiderations,
    }
  } catch {
    return null
  }
}

export function AuthProvider({ children }) {
  const posthog = usePostHog()
  const [user, setUser] = useState(() => readCurrentUser())
  const initialUserRef = useRef(user)
  const [page, setPage] = useState('home')

  useEffect(() => {
    const restoredUser = initialUserRef.current
    // Re-identify with the stored stable user ID when restoring an authenticated session.
    // Skip identify when no stored session exists rather than using a fallback ID.
    if (restoredUser) {
      posthog?.identify(restoredUser.id, { username: restoredUser.username })
    }
  }, [posthog])

  const login = async (username, password) => {
    // Trim username and reject blank credentials so we never identify or capture with an empty ID.
    const trimmedUsername = typeof username === 'string' ? username.trim() : ''
    if (!trimmedUsername || !password) return false

    const demoUsers = readDemoUsers()
    const existingUser = demoUsers[trimmedUsername]
    const isNewUser = !isValidStoredUser(existingUser)

    const localUser = isNewUser
      ? {
          id: crypto.randomUUID(),
          username: trimmedUsername,
          burritoConsiderations: 0,
        }
      : {
          id: existingUser.id.trim(),
          username: trimmedUsername,
          burritoConsiderations: existingUser.burritoConsiderations,
        }

    saveDemoUser(localUser)
    window.localStorage.setItem(CURRENT_USER_KEY, JSON.stringify(localUser))
    setUser(localUser)

    // Identify with the stable UUID primary key and pass username only as a person property.
    posthog?.identify(localUser.id, { username: localUser.username })
    // Keep PII such as username out of event properties.
    posthog?.capture('user_logged_in', { is_new_user: isNewUser })

    return true
  }

  const logout = () => {
    setUser(null)
    setPage('home')
    window.localStorage.removeItem(CURRENT_USER_KEY)
  }

  const setUserState = (newUser) => {
    setUser(newUser)
    saveDemoUser(newUser)
    window.localStorage.setItem(CURRENT_USER_KEY, JSON.stringify(newUser))
  }

  return (
    <AuthContext.Provider value={{ user, login, logout, setUser: setUserState, page, setPage }}>
      {children}
    </AuthContext.Provider>
  )
}

// eslint-disable-next-line react-refresh/only-export-components
export function useAuth() {
  const context = useContext(AuthContext)
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider')
  }
  return context
}

```

---

## src/main.jsx

```jsx
import './globals.css'

import { StrictMode } from 'react'
import ReactDOM from 'react-dom/client'
import App from './App'

import posthog from 'posthog-js'
import { PostHogErrorBoundary, PostHogProvider } from '@posthog/react'

// Read the project token without a fallback value. When it is missing, leave the client uninitialized()
// and PostHogProvider rather than initializing the SDK with a placeholder key.
const posthogToken = import.meta.env.VITE_PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()

if (posthogToken) {
  posthog.init(posthogToken, {
    api_host: import.meta.env.VITE_PUBLIC_POSTHOG_HOST,
    defaults: '2026-08-30',
  })
} else if (import.meta.env.DEV) {
  console.error('VITE_PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once VITE_PUBLIC_POSTHOG_PROJECT_TOKEN is configured')
}

const root = document.getElementById('root')
if (!root) throw new Error('Root element not found')

const app = <App />

ReactDOM.createRoot(root).render(
  <StrictMode>
    {posthogToken ? (
      <PostHogProvider client={posthog}>
        <PostHogErrorBoundary>{app}</PostHogErrorBoundary>
      </PostHogProvider>
    ) : (
      app
    )}
  </StrictMode>,
)

```

---

## src/pages/Burrito.jsx

```jsx
import { useAuth } from '../contexts/AuthContext'
import { useFeatureFlagEnabled, usePostHog } from '@posthog/react'

export default function Burrito() {
  const { user, setUser } = useAuth()
  const posthog = usePostHog()
  const showSpecialBurrito = useFeatureFlagEnabled('special-burrito')

  if (!user) return null

  const handleConsider = () => {
    const updatedUser = {
      ...user,
      burritoConsiderations: user.burritoConsiderations + 1,
    }
    setUser(updatedUser)

    // Capture burrito consideration event without PII such as username in event properties.
    posthog?.capture('burrito_considered', {
      total_considerations: updatedUser.burritoConsiderations,
    })
  }

  return (
    <div className="container">
      <h1>Burrito Consideration Zone</h1>

      {showSpecialBurrito && (
        <div className="special-burrito">
          <p>Special burrito mode is enabled for your session!</p>
        </div>
      )}

      <div className="burrito-stats">
        <p>Times considered: <strong>{user.burritoConsiderations}</strong></p>
        <button onClick={handleConsider} className="btn-burrito">
          Consider a Burrito
        </button>
      </div>

      <div className="burrito-info">
        <h2>Why Consider Burritos?</h2>
        <ul>
          <li>They are delicious</li>
          <li>They are portable</li>
          <li>They contain multiple food groups</li>
          <li>They bring joy</li>
        </ul>
      </div>
    </div>
  )
}

```

---

## src/pages/Home.jsx

```jsx
import { useState } from 'react'
import { useAuth } from '../contexts/AuthContext'

export default function Home() {
  const { user, login } = useAuth()
  const [username, setUsername] = useState('')
  const [password, setPassword] = useState('')
  const [error, setError] = useState('')

  const handleSubmit = async (e) => {
    e.preventDefault()
    setError('')

    // Trim username before login so blank input never triggers user identification or events.
    const trimmedUsername = username.trim()
    if (!trimmedUsername || !password) {
      setError('Please provide both username and password')
      return
    }

    const success = await login(trimmedUsername, password)
    if (success) {
      setUsername('')
      setPassword('')
    } else {
      setError('Please provide both username and password')
    }
  }

  if (user) {
    return (
      <div className="container">
        <h1>Welcome back, {user.username}!</h1>
        <p>You are logged in. Feel free to explore:</p>
        <ul>
          <li>Consider the potential of burritos</li>
          <li>View your profile and statistics</li>
        </ul>
      </div>
    )
  }

  return (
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

        <button type="submit" className="btn-primary">Sign In</button>
      </form>

      <p className="note">
        Note: This is a demo app. Use any username and password to sign in.
      </p>
    </div>
  )
}

```

---

## src/pages/Profile.jsx

```jsx
import { useAuth } from '../contexts/AuthContext'

export default function Profile() {
  const { user } = useAuth()

  if (!user) return null

  return (
    <div className="container">
      <h1>User Profile</h1>

      <div className="stats">
        <h2>Your Information</h2>
        <p><strong>Username:</strong> {user.username}</p>
        <p><strong>Burrito Considerations:</strong> {user.burritoConsiderations}</p>
      </div>

      <div style={{ marginTop: '2rem' }}>
        <h3>Your Burrito Journey</h3>
        {user.burritoConsiderations === 0 ? (
          <p>You haven&apos;t considered any burritos yet. Visit the Burrito Consideration page to start!</p>
        ) : user.burritoConsiderations < 5 ? (
          <p>You&apos;re getting the hang of burrito consideration!</p>
        ) : user.burritoConsiderations < 10 ? (
          <p>You&apos;re becoming a burrito consideration expert!</p>
        ) : (
          <p>You are a true burrito consideration master!</p>
        )}
      </div>
    </div>
  )
}

```

---

## vite.config.js

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})

```

---

