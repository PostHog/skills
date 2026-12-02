# PostHog sveltekit Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/sveltekit

---

## README.md

# SvelteKit PostHog example

This example demonstrates how to integrate PostHog with a SvelteKit application, including:

- Client-side PostHog initialization using SvelteKit hooks
- Server-side PostHog tracking with the Node.js SDK
- Reverse proxy to avoid ad blockers
- User identification on login and session restore
- Error tracking with `captureException` on both client and server
- Session replay configuration

## Getting started

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy the example environment file and add your PostHog credentials:

```bash
cp .env.example .env
```

Edit `.env` with your PostHog project token:

```
PUBLIC_POSTHOG_PROJECT_TOKEN=
PUBLIC_POSTHOG_HOST=https://us.i.posthog.com
```

You can find your project token in your [PostHog project settings](https://app.posthog.com/project/settings). Leave `PUBLIC_POSTHOG_PROJECT_TOKEN` blank until you have a real token. When the token is unset, the app still builds and runs, logs an error in browser development builds and a warning on the server outside production, and skips PostHog initialization.

### 3. Run the development server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) to view the app.

## Project structure

```
src/
├── lib/
│   ├── auth.svelte.ts              # Auth context with Svelte 5 runes and session restore
│   ├── components/
│   │   └── Header.svelte           # Navigation component
│   └── server/
│       └── posthog.ts              # Server-side PostHog singleton
├── routes/
│   ├── +layout.svelte              # Root layout with auth provider
│   ├── +page.svelte                # Home/login page
│   ├── burrito/
│   │   └── +page.svelte            # Event tracking demo
│   ├── profile/
│   │   └── +page.svelte            # Error tracking demo
│   └── api/
│       └── auth/
│           └── login/
│               └── +server.ts      # Login API with server-side tracking
├── hooks.client.ts                 # Client-side PostHog init + error handling
├── hooks.server.ts                 # Server hooks with reverse proxy + error handling
├── app.css                         # Global styles
└── app.html                        # HTML template
```

## Key integration points

### Client-side initialization (`src/hooks.client.ts`)

PostHog is initialized in the SvelteKit client hooks `init` function, which runs once when the app starts in the browser:

```typescript
import posthog from 'posthog-js';
import { env } from '$env/dynamic/public';
import { dev } from '$app/environment';

export async function init() {
  const token = env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim();
  if (!token) {
    if (dev) {
      console.error('PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once PUBLIC_POSTHOG_PROJECT_TOKEN is configured');
    }
    return;
  }

  posthog.init(token, {
    api_host: '/ingest',
    ui_host: env.PUBLIC_POSTHOG_HOST?.includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
    defaults: '2026-08-30',
    capture_exceptions: true,
    tracing_headers: [window.location.hostname]
  });
}
```

### Server-side tracking (`src/lib/server/posthog.ts`)

A singleton pattern ensures one PostHog client instance for server-side tracking, returning `null` when unconfigured:

```typescript
import { PostHog } from 'posthog-node';
import { env } from '$env/dynamic/public';

let posthogClient: PostHog | null = null;
let hasWarnedMissingToken = false;

export function getPostHogClient(): PostHog | null {
  const token = env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim();
  if (!token) {
    if (!import.meta.env.PROD && !hasWarnedMissingToken) {
      hasWarnedMissingToken = true;
      console.warn('PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once PUBLIC_POSTHOG_PROJECT_TOKEN is configured');
    }
    return null;
  }

  if (!posthogClient) {
    posthogClient = new PostHog(token, {
      host: env.PUBLIC_POSTHOG_HOST || 'https://us.i.posthog.com',
      flushAt: 1,
      flushInterval: 0,
      requestTimeout: 2000,
      fetchRetryCount: 0,
      enableExceptionAutocapture: true
    });
  }
  return posthogClient;
}
```

### Reverse proxy (`src/hooks.server.ts`)

Ad blockers drop events sent to PostHog's domain. The server hook in this example sends them through your own domain instead. It forwards `/ingest/static/*` and `/ingest/array/*` to PostHog's assets host and every other `/ingest/*` request to PostHog's ingestion host. It also sets the `host` header, forwards the client IP for geolocation, and removes cookies and non-PostHog credentials from the forwarded request. `src/hooks.client.ts` sets `api_host: '/ingest'` so the SDK uses that path, and `ui_host` keeps toolbar links pointing at PostHog.

```typescript
export const handle: Handle = async ({ event, resolve }) => {
  if (event.url.pathname.startsWith('/ingest')) {
    // Proxy to PostHog...
  }
  return resolve(event);
};
```

The proxy follows the region in `PUBLIC_POSTHOG_HOST`: `https://us.i.posthog.com` or `https://eu.i.posthog.com`. It derives the ingestion host, the assets host (`-assets.i.posthog.com`), and `ui_host` (`https://us.posthog.com` or `https://eu.posthog.com`) from that one value, so an EU project only needs to set `PUBLIC_POSTHOG_HOST`. Pick a proxy path unique to your app rather than a common name such as `/analytics` or `/telemetry`.

The hook only runs with server-side rendering. If you deploy with `adapter-static`, use the [managed reverse proxy](https://posthog.com/docs/advanced/proxy/managed-reverse-proxy) instead.

### User identification (`src/lib/auth.svelte.ts`)

Identify users with a stable user ID on login and when restoring an authenticated session from `localStorage`, keeping `username` in person properties rather than event properties:

```typescript
import posthog from 'posthog-js';

// On login
posthog.identify(userData.id, { username });
posthog.capture('user_logged_in', { login_method: 'username' });

// On logout (only when authenticated)
if (this.user) {
  posthog.capture('user_logged_out');
  posthog.reset();
}
```

### Error tracking (`src/hooks.client.ts` and `src/hooks.server.ts`)

Client errors are captured via `HandleClientError`, and unhandled server errors are captured via `HandleServerError` using the forwarded `x-posthog-distinct-id` header or a per-request personless UUID when absent:

```typescript
export const handleError: HandleServerError = async ({ error, event, status, message }) => {
  const posthog = getPostHogClient();
  if (posthog) {
    const headerDistinctId = event.request.headers.get('x-posthog-distinct-id')?.trim();
    const sessionId = event.request.headers.get('x-posthog-session-id')?.trim();
    const distinctId = headerDistinctId ? headerDistinctId : crypto.randomUUID();
    const options = headerDistinctId ? undefined : { process_person_profile: false };

    posthog.captureException(error, {
      distinctId,
      properties: {
        $session_id: sessionId || undefined,
        status,
        message
      },
      options
    });

    await posthog.flush().catch(() => {});
  }
  return { message, status };
};
```

You can also manually capture errors:

```typescript
try {
  // Some operation
} catch (err) {
  posthog.captureException(err);
}
```

### Session replay configuration

For session replay to work correctly, add this to `svelte.config.js`:

```javascript
export default {
  kit: {
    paths: {
      relative: false
    }
  }
};
```

## Features demonstrated

1. **Login page** (`/`) - User authentication with PostHog identification
2. **Burrito page** (`/burrito`) - Custom event tracking with non-PII properties
3. **Profile page** (`/profile`) - Error tracking demonstration

## Learn more

- [PostHog Svelte documentation](https://posthog.com/docs/libraries/svelte)
- [PostHog SvelteKit proxy setup](https://posthog.com/docs/advanced/proxy/sveltekit)
- [SvelteKit documentation](https://svelte.dev/docs/kit)

---

## .env.example

```example
# PostHog configuration
# Get your PostHog project token from: https://app.posthog.com/project/settings
PUBLIC_POSTHOG_PROJECT_TOKEN=
PUBLIC_POSTHOG_HOST=https://us.i.posthog.com

```

---

## .npmrc

```
engine-strict=true
min-release-age=7

```

---

## src/app.d.ts

```ts
// See https://svelte.dev/docs/kit/types#app.d.ts
// for information about these interfaces
declare global {
	namespace App {
		// interface Error {}
		// interface Locals {}
		// interface PageData {}
		// interface PageState {}
		// interface Platform {}
	}
}

export {};

```

---

## src/app.html

```html
<!doctype html>
<html lang="en">
	<head>
		<meta charset="utf-8" />
		<meta name="viewport" content="width=device-width, initial-scale=1" />
		%sveltekit.head%
	</head>
	<body data-sveltekit-preload-data="hover">
		<div style="display: contents">%sveltekit.body%</div>
	</body>
</html>

```

---

## src/hooks.client.ts

```ts
import posthog from 'posthog-js';
import { env } from '$env/dynamic/public';
import { dev } from '$app/environment';
import type { HandleClientError } from '@sveltejs/kit';

// Initialize PostHog when the app starts in the browser
export async function init() {
	const token = env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim();
	// Leave the client uninitialized when the token is missing instead of passing an empty or placeholder key.
	if (!token) {
		if (dev) {
			console.error('PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once PUBLIC_POSTHOG_PROJECT_TOKEN is configured');
		}
		return;
	}

	posthog.init(token, {
		api_host: '/ingest',
		ui_host: env.PUBLIC_POSTHOG_HOST?.includes('eu.') ? 'https://eu.posthog.com' : 'https://us.posthog.com',
		defaults: '2026-08-30',
		capture_exceptions: true,
		tracing_headers: [window.location.hostname]
	});
}

// Capture client-side errors with PostHog
export const handleError: HandleClientError = async ({ error, status, message }) => {
	if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
		posthog.captureException(error);
	}

	return {
		message,
		status
	};
};

```

---

## src/hooks.server.ts

```ts
import type { Handle, HandleServerError } from '@sveltejs/kit';
import { env } from '$env/dynamic/public';
import { getPostHogClient } from '$lib/server/posthog';

// Handle requests - includes reverse proxy for PostHog
export const handle: Handle = async ({ event, resolve }) => {
	const { pathname } = event.url;

	// Reverse proxy for PostHog - route /ingest requests to PostHog servers
	if (pathname.startsWith('/ingest')) {
		const useAssetHost = pathname.startsWith('/ingest/static/') || pathname.startsWith('/ingest/array/');
		// Proxy to the region in PUBLIC_POSTHOG_HOST: us.i.posthog.com or eu.i.posthog.com
		const apiHostname = new URL(env.PUBLIC_POSTHOG_HOST || 'https://us.i.posthog.com').hostname;
		const hostname = useAssetHost ? apiHostname.replace('.i.posthog.com', '-assets.i.posthog.com') : apiHostname;

		const url = new URL(event.request.url);
		url.protocol = 'https:';
		url.hostname = hostname;
		url.port = '443';
		url.pathname = pathname.replace(/^\/ingest/, '');

		const headers = new Headers(event.request.headers);
		headers.set('host', hostname);
		// Remove cookies before forwarding to PostHog
		headers.delete('cookie');
		// Forward PostHog keys (Bearer phc_, phs_ or phx_), which the SDKs need. Strip any other credentials.
		if (!/^Bearer ph[csx]_/.test(headers.get('authorization') ?? '')) {
			headers.delete('authorization');
		}
		headers.set('accept-encoding', '');

		const clientIp = event.request.headers.get('x-forwarded-for') || event.getClientAddress();
		if (clientIp) {
			headers.set('x-forwarded-for', clientIp);
		}

		const response = await fetch(url.toString(), {
			method: event.request.method,
			headers,
			body: event.request.body,
			// @ts-expect-error - duplex is required for streaming request bodies
			duplex: 'half'
		});

		return response;
	}

	return resolve(event);
};

// Capture server-side errors with PostHog
export const handleError: HandleServerError = async ({ error, event, status, message }) => {
	const posthog = getPostHogClient();

	if (posthog) {
		const headerDistinctId = event.request.headers.get('x-posthog-distinct-id')?.trim();
		const sessionId = event.request.headers.get('x-posthog-session-id')?.trim();

		// Never use a shared literal ID like 'server' or 'anonymous', which merges unrelated visitors into one profile.
		// When the client tracing header is absent on an unhandled error, generate a per-request UUID with personless processing.
		const distinctId = headerDistinctId ? headerDistinctId : crypto.randomUUID();
		const options = headerDistinctId ? undefined : { process_person_profile: false };

		posthog.captureException(error, {
			distinctId,
			properties: {
				$session_id: sessionId || undefined,
				status,
				message
			},
			options
		});

		// handleError runs per request, so flush queued events and ignore delivery errors before returning.
		await posthog.flush().catch(() => {});
	}

	return {
		message,
		status
	};
};

```

---

## src/lib/auth.svelte.ts

```ts
import { getContext, setContext } from 'svelte';
import posthog from 'posthog-js';
import { browser } from '$app/environment';
import { env } from '$env/dynamic/public';

export interface User {
	id: string;
	username: string;
	burritoConsiderations: number;
}

const AUTH_KEY = Symbol('auth');

// Class-based auth state using Svelte 5 $state in class fields
export class AuthState {
	user = $state<User | null>(null);

	constructor() {
		// Restore user from localStorage on creation in the browser and re-identify with the stable user ID.
		if (browser) {
			const storedUsername = localStorage.getItem('currentUser')?.trim();
			const storedUserId = localStorage.getItem('currentUserId')?.trim();
			const storedCount = parseInt(localStorage.getItem('burritoConsiderations') || '0', 10);
			if (storedUsername && storedUserId) {
				this.user = {
					id: storedUserId,
					username: storedUsername,
					burritoConsiderations: Number.isNaN(storedCount) ? 0 : storedCount
				};
				if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
					posthog.identify(storedUserId, { username: storedUsername });
				}
			}
		}
	}

	login = async (username: string, password: string): Promise<boolean> => {
		const trimmedUsername = username.trim();
		// Reject blank login inputs before calling the API, identify, or capture rather than using a fallback identity.
		if (!trimmedUsername || !password) {
			return false;
		}

		try {
			const response = await fetch('/api/auth/login', {
				method: 'POST',
				headers: { 'Content-Type': 'application/json' },
				body: JSON.stringify({ username: trimmedUsername, password })
			});

			if (response.ok) {
				const { user: userData } = await response.json();
				if (!userData?.id) {
					return false;
				}
				this.user = userData as User;

				if (browser) {
					localStorage.setItem('currentUser', trimmedUsername);
					localStorage.setItem('currentUserId', userData.id);
					localStorage.setItem('burritoConsiderations', String(userData.burritoConsiderations ?? 0));
					if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
						// Identify with the stable user ID and keep username in person properties, never in capture event properties.
						posthog.identify(userData.id, { username: trimmedUsername });
						posthog.capture('user_logged_in', { login_method: 'username' });
					}
				}

				return true;
			}
			return false;
		} catch (error) {
			console.error('Login error:', error);
			return false;
		}
	};

	logout = (): void => {
		// Only capture logout and reset PostHog when transitioning out of an authenticated session.
		if (!this.user) {
			return;
		}
		if (browser) {
			if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
				posthog.capture('user_logged_out');
				posthog.reset();
			}
			localStorage.removeItem('currentUser');
			localStorage.removeItem('currentUserId');
			localStorage.removeItem('burritoConsiderations');
		}
		this.user = null;
	};

	incrementBurritoConsiderations = (): void => {
		if (this.user) {
			const nextCount = this.user.burritoConsiderations + 1;
			this.user = {
				...this.user,
				burritoConsiderations: nextCount
			};
			if (browser) {
				localStorage.setItem('burritoConsiderations', String(nextCount));
			}
		}
	};
}

export function setAuthContext(auth: AuthState) {
	setContext(AUTH_KEY, auth);
}

export function getAuthContext(): AuthState {
	return getContext<AuthState>(AUTH_KEY);
}

```

---

## src/lib/components/Header.svelte

```svelte
<script lang="ts">
	import { getAuthContext } from '$lib/auth.svelte';

	const auth = getAuthContext();
</script>

<header class="header">
	<div class="header-container">
		<nav>
			<a href="/">Home</a>
			{#if auth.user}
				<a href="/burrito">Burrito</a>
				<a href="/profile">Profile</a>
			{/if}
		</nav>
		<div class="user-section">
			{#if auth.user}
				<span>Welcome, {auth.user.username}</span>
				<button class="btn-logout" onclick={() => auth.logout()}>Logout</button>
			{/if}
		</div>
	</div>
</header>

```

---

## src/lib/index.ts

```ts
// place files you want to import through the `$lib` alias in this folder.

```

---

## src/lib/server/posthog.ts

```ts
import { PostHog } from 'posthog-node';
import { env } from '$env/dynamic/public';

let posthogClient: PostHog | null = null;
let hasWarnedMissingToken = false;

export function getPostHogClient(): PostHog | null {
	const token = env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim();
	// Return null when the project token is missing instead of constructing a client with an empty or placeholder key.
	if (!token) {
		if (!import.meta.env.PROD && !hasWarnedMissingToken) {
			hasWarnedMissingToken = true;
			console.warn('PUBLIC_POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once PUBLIC_POSTHOG_PROJECT_TOKEN is configured');
		}
		return null;
	}

	if (!posthogClient) {
		posthogClient = new PostHog(token, {
			host: env.PUBLIC_POSTHOG_HOST || 'https://us.i.posthog.com',
			flushAt: 1,
			flushInterval: 0,
			requestTimeout: 2000,
			fetchRetryCount: 0,
			enableExceptionAutocapture: true
		});
	}
	return posthogClient;
}

export async function shutdownPostHog() {
	if (posthogClient) {
		await posthogClient.shutdown(3000);
		posthogClient = null;
	}
}

```

---

## src/routes/+layout.svelte

```svelte
<script lang="ts">
	import { AuthState, setAuthContext } from '$lib/auth.svelte';
	import Header from '$lib/components/Header.svelte';
	import '../app.css';

	let { children } = $props();

	// Create and provide auth context
	const auth = new AuthState();
	setAuthContext(auth);
</script>

<svelte:head>
	<title>Burrito consideration app</title>
	<meta name="description" content="Consider the potential of burritos with PostHog analytics" />
</svelte:head>

<Header />
<main>
	{@render children()}
</main>

```

---

## src/routes/+page.svelte

```svelte
<script lang="ts">
	import { getAuthContext } from '$lib/auth.svelte';

	const auth = getAuthContext();

	let username = $state('');
	let password = $state('');
	let error = $state('');

	async function handleSubmit(e: Event) {
		e.preventDefault();
		error = '';

		try {
			const success = await auth.login(username, password);
			if (success) {
				username = '';
				password = '';
			} else {
				error = 'Please provide both username and password';
			}
		} catch (err) {
			console.error('Login failed:', err);
			error = 'An error occurred during login';
		}
	}
</script>

<div class="container">
	{#if auth.user}
		<h1>Welcome back, {auth.user.username}!</h1>
		<p>You are logged in. Check out the navigation to explore features.</p>
		<ul>
			<li><a href="/burrito">Consider a burrito</a></li>
			<li><a href="/profile">View your profile</a></li>
		</ul>
	{:else}
		<h1>Welcome to Burrito consideration app</h1>
		<p>Sign in to start considering burritos.</p>

		<form class="form" onsubmit={handleSubmit}>
			<div class="form-group">
				<label for="username">Username:</label>
				<input type="text" id="username" bind:value={username} required />
			</div>

			<div class="form-group">
				<label for="password">Password:</label>
				<input type="password" id="password" bind:value={password} required />
			</div>

			{#if error}
				<p class="error">{error}</p>
			{/if}

			<button type="submit" class="btn-primary">Sign In</button>
		</form>

		<p class="note">
			Enter any username and password to sign in. This is a demo app.
		</p>
	{/if}
</div>

```

---

## src/routes/api/auth/login/+server.ts

```ts
import { json } from '@sveltejs/kit';
import type { RequestHandler } from './$types';
import { getPostHogClient } from '$lib/server/posthog';

const users = new Map<string, { id: string; username: string; burritoConsiderations: number }>();

export const POST: RequestHandler = async ({ request }) => {
	const { username, password } = await request.json();
	const trimmedUsername = typeof username === 'string' ? username.trim() : '';

	// Reject empty credentials early so login never creates or tracks a blank user identity.
	if (!trimmedUsername || !password) {
		return json({ error: 'Username and password required' }, { status: 400 });
	}

	let user = users.get(trimmedUsername);
	const isNewUser = !user;

	if (!user) {
		user = { id: crypto.randomUUID(), username: trimmedUsername, burritoConsiderations: 0 };
		users.set(trimmedUsername, user);
	}

	const sessionId = request.headers.get('x-posthog-session-id')?.trim();
	const posthog = getPostHogClient();

	// Only capture when PostHog is configured and a stable user ID exists, keeping PII out of event properties.
	if (posthog && user.id) {
		posthog.withContext(
			{
				distinctId: user.id,
				sessionId: sessionId || undefined
			},
			() => {
				posthog.capture({
					event: 'server_login',
					properties: {
						isNewUser,
						source: 'api'
					}
				});
			}
		);

		// Flush queued events in this short-lived handler and ignore delivery errors so login still succeeds.
		await posthog.flush().catch(() => {});
	}

	return json({ success: true, user });
};

```

---

## src/routes/burrito/+page.svelte

```svelte
<script lang="ts">
	import { goto } from '$app/navigation';
	import { browser } from '$app/environment';
	import { env } from '$env/dynamic/public';
	import posthog from 'posthog-js';
	import { getAuthContext } from '$lib/auth.svelte';

	const auth = getAuthContext();

	let hasConsidered = $state(false);

	// Redirect to home if not logged in
	$effect(() => {
		if (browser && !auth.user) {
			goto('/');
		}
	});

	function handleConsideration() {
		// Skip capture when no user is logged in instead of using a fallback identity.
		if (!auth.user) return;

		auth.incrementBurritoConsiderations();
		hasConsidered = true;
		setTimeout(() => (hasConsidered = false), 2000);

		// Capture burrito consideration event without PII such as username in event properties.
		if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
			posthog.capture('burrito_considered', {
				total_considerations: auth.user.burritoConsiderations
			});
		}
	}
</script>

<div class="container">
	{#if auth.user}
		<h1>Burrito consideration zone</h1>
		<p>This is where you consider the infinite potential of burritos.</p>
		<p>Current considerations: <strong>{auth.user.burritoConsiderations}</strong></p>

		<button class="btn-burrito" onclick={handleConsideration}>
			I have considered the burrito potential
		</button>

		{#if hasConsidered}
			<p class="success">
				Thank you for your consideration! Count: {auth.user.burritoConsiderations}
			</p>
		{/if}

		<div class="note">
			<p>Each consideration is tracked as a PostHog event with custom properties.</p>
		</div>
	{:else}
		<p>Please log in to consider burritos.</p>
	{/if}
</div>

```

---

## src/routes/profile/+page.svelte

```svelte
<script lang="ts">
	import { goto } from '$app/navigation';
	import { browser } from '$app/environment';
	import { env } from '$env/dynamic/public';
	import posthog from 'posthog-js';
	import { getAuthContext } from '$lib/auth.svelte';

	const auth = getAuthContext();

	// Redirect to home if not logged in
	$effect(() => {
		if (browser && !auth.user) {
			goto('/');
		}
	});

	function triggerTestError() {
		try {
			throw new Error('Test error for PostHog error tracking');
		} catch (err) {
			if (env.PUBLIC_POSTHOG_PROJECT_TOKEN?.trim()) {
				posthog.captureException(err);
			}
			console.error('Captured error:', err);
			alert('Error captured and sent to PostHog!');
		}
	}
</script>

<div class="container">
	{#if auth.user}
		<h1>User profile</h1>

		<div class="stats">
			<h2>Your information</h2>
			<p><strong>Username:</strong> {auth.user.username}</p>
			<p><strong>Burrito considerations:</strong> {auth.user.burritoConsiderations}</p>
		</div>

		<h2 style="margin-top: 2rem;">Error tracking demo</h2>
		<p>Click the button below to trigger a test error that will be captured by PostHog.</p>

		<button class="btn-primary" onclick={triggerTestError} style="margin-top: 1rem;">
			Trigger test error (for PostHog)
		</button>

		<div class="note">
			<p>This demonstrates PostHog's error tracking capabilities.</p>
			<p>The error will appear in your PostHog error tracking dashboard.</p>
		</div>
	{:else}
		<p>Please log in to view your profile.</p>
	{/if}
</div>

```

---

## static/robots.txt

```txt
# allow crawling everything by default
User-agent: *
Disallow:

```

---

## svelte.config.js

```js
import adapter from '@sveltejs/adapter-auto';
import { vitePreprocess } from '@sveltejs/vite-plugin-svelte';

/** @type {import('@sveltejs/kit').Config} */
const config = {
	// Consult https://svelte.dev/docs/kit/integrations
	// for more information about preprocessors
	preprocess: vitePreprocess(),

	kit: {
		// adapter-auto only supports some environments, see https://svelte.dev/docs/kit/adapter-auto for a list.
		// If your environment is not supported, or you settled on a specific environment, switch out the adapter.
		// See https://svelte.dev/docs/kit/adapters for more information about adapters.
		adapter: adapter(),
		// Required for PostHog session replay to work correctly with SSR
		paths: {
			relative: false
		}
	}
};

export default config;

```

---

## vite.config.ts

```ts
import { sveltekit } from '@sveltejs/kit/vite';
import { defineConfig } from 'vite';

export default defineConfig({
	plugins: [sveltekit()]
});

```

---

