# PostHog go Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/go

---

## README.md

# PostHog Go example

This is a [Go](https://go.dev) example demonstrating PostHog integration with product analytics, feature flags, user identification, and error tracking using the server-side Go SDK and the standard library `net/http`.

## Features

- **Product analytics**: Track user events and behaviors
- **User identification**: Associate events with a stable UUID via person properties (`$set`), while signed-out visitors get a random cookie UUID and personless events
- **Feature flags**: Control feature rollouts with PostHog feature flags
- **Error tracking**: Report exceptions to PostHog error tracking
- **Server-side tracking**: All tracking happens server-side with the `posthog-go` SDK
- **Single client per process**: One PostHog client for the whole app when configured, flushed on shutdown

## Getting started

### 1. Install dependencies

```bash
go get github.com/posthog/posthog-go/v2
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your values, then export them:

```bash
export POSTHOG_PROJECT_TOKEN=your_posthog_project_token
export POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings).

### 3. Run the app

```bash
go run .
```

Open [http://localhost:8000](http://localhost:8000) with your browser to see the app.

## Project structure

```
go/
├── go.mod            # Module definition and the posthog-go dependency
├── .env.example      # Environment variable template
├── .gitignore
├── main.go           # Entry point: server wiring and graceful shutdown
├── posthog.go        # Optional process-wide PostHog client from env
└── handlers.go       # Routes: login, logout, events, flags, error tracking
```

## Key integration points

### PostHog client and configuration (posthog.go)

Read `POSTHOG_PROJECT_TOKEN` and `POSTHOG_HOST` from the environment so secrets never live in source. When `POSTHOG_PROJECT_TOKEN` is missing or blank, log a warning outside production and return `nil, nil` instead of calling `posthog.NewWithConfig` with an empty token. When configured, create **one client per process** and share it across every request handler.

```go
projectToken := strings.TrimSpace(os.Getenv("POSTHOG_PROJECT_TOKEN"))
if projectToken == "" {
    if os.Getenv("GO_ENV") != "production" && os.Getenv("APP_ENV") != "production" {
        slog.Warn("POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured")
    }
    return nil, nil
}

host := strings.TrimSpace(os.Getenv("POSTHOG_HOST"))
if host == "" {
    host = "https://us.i.posthog.com"
}

client, err := posthog.NewWithConfig(projectToken, posthog.Config{
    Endpoint: host,
})
```

### User identification (handlers.go)

Validate login input and return `400 Bad Request` when blank rather than falling back to a shared placeholder id. Map each login account to a stable UUID stored in memory, keep that UUID in the `user_id` cookie, and set person properties via `$set` on `user_logged_in` without putting PII in event properties.

```go
userID := a.userIDForAccount(accountKey)

if a.posthog != nil {
    _ = a.posthog.Enqueue(posthog.Capture{
        DistinctId: userID,
        Event:      "user_logged_in",
        Properties: posthog.NewProperties().
            Set("login_method", loginMethod).
            Set("$set", personProps),
    })
}
```

### Signed-out visitors (handlers.go)

The `visitor` helper returns the distinct id and whether the visitor is anonymous. Signed-in users (a `user_id` cookie) keep their stable UUID. For everyone else it generates a random UUID, stores it in an `anon_id` cookie so it is reused for the rest of the visit, and the `options` helper sets the `process_person_profile` option to `false` so PostHog does not create a person profile for them.

```go
userId, anonymous := visitor(w, r)

if a.posthog != nil {
    _ = a.posthog.Enqueue(posthog.Capture{
        DistinctId: userId,
        Event:      "burrito_considered",
        Options:    options(anonymous),
    })
}
```

Feature flags use the same visitor id, so flag evaluation works for anonymous visitors too.

### Event tracking (handlers.go)

Capture a business event with the visitor's distinct id, non-PII event properties via `posthog.NewProperties()`, and `options(anonymous)`.

```go
if a.posthog != nil {
    _ = a.posthog.Enqueue(posthog.Capture{
        DistinctId: userId,
        Event:      "burrito_considered",
        Properties: posthog.NewProperties().
            Set("total_considerations", count),
        Options: options(anonymous),
    })
}
```

### Feature flags (handlers.go)

Evaluate flags once per request with `EvaluateFlags`, then read individual flags off the returned snapshot with `IsEnabled`. This is the current API, so avoid the deprecated per-flag helpers.

```go
if a.posthog != nil {
    flags, err := a.posthog.EvaluateFlags(posthog.EvaluateFlagsPayload{
        DistinctId: userId,
        FlagKeys:   []string{"new-dashboard-feature"},
    })
    if err == nil {
        showNewFeature = flags.IsEnabled("new-dashboard-feature")
    }
}
```

### Error tracking (handlers.go)

Report an exception with `posthog.NewDefaultException` (timestamp, distinct id, exception type, message) and enqueue it when the PostHog client is configured.

```go
if err := riskyOperation(); err != nil && a.posthog != nil {
    exception := posthog.NewDefaultException(
        time.Now(),
        userId,
        "ProfileDataError",
        err.Error(),
    )
    exception.Options = options(anonymous)
    _ = a.posthog.Enqueue(exception)
}
```

### Flush and shutdown (main.go)

Call `client.Close()` on shutdown when `client != nil` so the background batch of queued events is flushed before the process exits. Here it is wired to `SIGINT` and `SIGTERM`.

```go
stop := make(chan os.Signal, 1)
signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)
<-stop

if client != nil {
    if err := client.Close(); err != nil {
        log.Printf("error closing PostHog client: %v", err)
    }
}
```

## Learn more

- [PostHog Go integration](https://posthog.com/docs/libraries/go)
- [PostHog feature flags](https://posthog.com/docs/feature-flags)
- [PostHog error tracking](https://posthog.com/docs/error-tracking)
- [PostHog documentation](https://posthog.com/docs)
- [Go documentation](https://go.dev/doc/)

---

## .env.example

```example
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com

```

---

## go.mod

```mod
module posthog-go-example

go 1.22

require (
	github.com/google/uuid v1.6.0
	github.com/posthog/posthog-go/v2 v2.1.1
)

require (
	github.com/andybalholm/brotli v1.1.1 // indirect
	github.com/goccy/go-json v0.10.6 // indirect
	github.com/hashicorp/golang-lru/v2 v2.0.7 // indirect
	github.com/klauspost/compress v1.17.11 // indirect
	golang.org/x/sys v0.21.0 // indirect
	golang.org/x/text v0.21.0 // indirect
)

```

---

## go.sum

```sum
github.com/andybalholm/brotli v1.1.1 h1:PR2pgnyFznKEugtsUo0xLdDop5SKXd5Qf5ysW+7XdTA=
github.com/andybalholm/brotli v1.1.1/go.mod h1:05ib4cKhjx3OQYUY22hTVd34Bc8upXjOLL2rKwwZBoA=
github.com/davecgh/go-spew v1.1.1 h1:vj9j/u1bqnvCEfJOwUhtlOARqs3+rkHYY13jYWTU97c=
github.com/davecgh/go-spew v1.1.1/go.mod h1:J7Y8YcW2NihsgmVo/mv3lAwl/skON4iLHjSsI+c5H38=
github.com/goccy/go-json v0.10.6 h1:p8HrPJzOakx/mn/bQtjgNjdTcN+/S6FcG2CTtQOrHVU=
github.com/goccy/go-json v0.10.6/go.mod h1:oq7eo15ShAhp70Anwd5lgX2pLfOS3QCiwU/PULtXL6M=
github.com/google/go-cmp v0.7.0 h1:wk8382ETsv4JYUZwIsn6YpYiWiBsYLSJiTsyBybVuN8=
github.com/google/go-cmp v0.7.0/go.mod h1:pXiqmnSA92OHEEa9HXL2W4E7lf9JzCmGVUdgjX3N/iU=
github.com/google/uuid v1.6.0 h1:NIvaJDMOsjHA8n1jAhLSgzrAzy1Hgr+hNrb57e+94F0=
github.com/google/uuid v1.6.0/go.mod h1:TIyPZe4MgqvfeYDBFedMoGGpEw/LqOeaOT+nhxU+yHo=
github.com/hashicorp/golang-lru/v2 v2.0.7 h1:a+bsQ5rvGLjzHuww6tVxozPZFVghXaHOwFs4luLUK2k=
github.com/hashicorp/golang-lru/v2 v2.0.7/go.mod h1:QeFd9opnmA6QUJc5vARoKUSoFhyfM2/ZepoAG6RGpeM=
github.com/klauspost/compress v1.17.11 h1:In6xLpyWOi1+C7tXUUWv2ot1QvBjxevKAaI6IXrJmUc=
github.com/klauspost/compress v1.17.11/go.mod h1:pMDklpSncoRMuLFrf1W9Ss9KT+0rH90U12bZKk7uwG0=
github.com/pmezard/go-difflib v1.0.0 h1:4DBwDE0NGyQoBHbLQYPwSUPoCMWR5BEzIk/f1lZbAQM=
github.com/pmezard/go-difflib v1.0.0/go.mod h1:iKH77koFhYxTK1pcRnkKkqfTogsbg7gZNVY4sRDYZ/4=
github.com/posthog/posthog-go/v2 v2.1.1 h1:ckq30YqUrWrgnHhWtMiwGYwO1kc62B4XO9KUtSLr054=
github.com/posthog/posthog-go/v2 v2.1.1/go.mod h1:uDmMhWSfIQB1M5xC9cU/smQjdt9HD0s6MbxdWC2beYI=
github.com/stretchr/testify v1.11.1 h1:7s2iGBzp5EwR7/aIZr8ao5+dra3wiQyKjjFuvgVKu7U=
github.com/stretchr/testify v1.11.1/go.mod h1:wZwfW3scLgRK+23gO65QZefKpKQRnfz6sD981Nm4B6U=
github.com/xyproto/randomstring v1.0.5 h1:YtlWPoRdgMu3NZtP45drfy1GKoojuR7hmRcnhZqKjWU=
github.com/xyproto/randomstring v1.0.5/go.mod h1:rgmS5DeNXLivK7YprL0pY+lTuhNQW3iGxZ18UQApw/E=
golang.org/x/sys v0.21.0 h1:rF+pYz3DAGSQAxAu1CbC7catZg4ebC4UIeIhKxBZvws=
golang.org/x/sys v0.21.0/go.mod h1:/VUhepiaJMQUp4+oa/7Zr1D23ma6VTLIYjOOTFZPUcA=
golang.org/x/text v0.21.0 h1:zyQAAkrwaneQ066sspRyJaG9VNi/YJ1NfzcGB3hZ/qo=
golang.org/x/text v0.21.0/go.mod h1:4IBbMaMmOPCJ8SecivzSH54+73PCFmPWxNTLm+vZkEQ=
gopkg.in/yaml.v3 v3.0.1 h1:fxVm/GzAzEWqLHuvctI91KS9hhNmmWOoWu0XTYJS7CA=
gopkg.in/yaml.v3 v3.0.1/go.mod h1:K4uyk7z7BCEPqu6E+C64Yfv1cQ7kz7rIZviUmN+EgEM=

```

---

## handlers.go

```go
package main

import (
	"errors"
	"fmt"
	"html"
	"log"
	"net/http"
	"strings"
	"sync"
	"time"

	"github.com/google/uuid"
	"github.com/posthog/posthog-go/v2"
)

// app holds the shared dependencies for every request handler. The optional
// PostHog client lives here and is reused across all requests.
type app struct {
	posthog posthog.Client
	mu      sync.RWMutex
	users   map[string]string
}

func (a *app) userIDForAccount(accountKey string) string {
	normalized := strings.ToLower(strings.TrimSpace(accountKey))
	a.mu.RLock()
	if a.users != nil {
		if existing, ok := a.users[normalized]; ok {
			a.mu.RUnlock()
			return existing
		}
	}
	a.mu.RUnlock()

	a.mu.Lock()
	defer a.mu.Unlock()
	if a.users == nil {
		a.users = make(map[string]string)
	}
	if existing, ok := a.users[normalized]; ok {
		return existing
	}
	id := uuid.NewString()
	a.users[normalized] = id
	return id
}

// visitor returns the distinct id for the current request and whether the
// visitor is anonymous.
//
// Signed-in users have a "user_id" cookie, and that stable UUID is the join key
// for all analytics and must match the id your frontend posthog.identify(...)
// call uses so server- and client-side events land on the same person.
//
// Signed-out visitors get a random UUID stored in a cookie so it is reused for
// the rest of the visit. Never share one fixed id across visitors because they
// would all collapse into a single person.
func visitor(w http.ResponseWriter, r *http.Request) (id string, anonymous bool) {
	if c, err := r.Cookie("user_id"); err == nil && strings.TrimSpace(c.Value) != "" {
		return strings.TrimSpace(c.Value), false
	}
	if c, err := r.Cookie("anon_id"); err == nil && strings.TrimSpace(c.Value) != "" {
		return strings.TrimSpace(c.Value), true
	}
	id = uuid.NewString()
	http.SetCookie(w, &http.Cookie{
		Name: "anon_id", Value: id, Path: "/",
		HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode,
	})
	return id, true
}

// options returns capture options for an event. Anonymous events set the
// process_person_profile option to false so PostHog does not create a person
// profile for the visitor.
func options(anonymous bool) posthog.Options {
	opts := posthog.NewOptions()
	if anonymous {
		opts.Set("process_person_profile", false)
	}
	return opts
}

// home renders the login form or a logout button once logged in.
func (a *app) home(w http.ResponseWriter, r *http.Request) {
	if r.URL.Path != "/" {
		http.NotFound(w, r)
		return
	}
	id, anonymous := visitor(w, r)
	status := "Signed in as"
	authControls := `<form method="POST" action="/logout"><button type="submit">Log out</button></form>`
	if anonymous {
		status = "Not signed in, anonymous visitor"
		authControls = `
		<form method="POST" action="/login">
			<label>Email <input name="email" type="email" required placeholder="fan@example.com"></label>
			<button type="submit">Log in</button>
		</form>`
	}
	page(w, "Burrito app", fmt.Sprintf(`
		<p>%s: <strong>%s</strong></p>
		%s
		<ul>
			<li><a href="/burrito">Consider a burrito</a> (event tracking)</li>
			<li><a href="/dashboard">Dashboard</a> (feature flag)</li>
			<li><a href="/profile">Profile</a> (error tracking)</li>
		</ul>`, status, html.EscapeString(id), authControls))
}

// login demonstrates user identification.
//
// The Go SDK identifies a user by capturing an event with person properties set
// via the "$set" property. The DistinctId is a stable UUID and never raw PII.
func (a *app) login(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	email := strings.TrimSpace(r.FormValue("email"))
	username := strings.TrimSpace(r.FormValue("username"))
	accountKey := email
	if accountKey == "" {
		accountKey = username
	}

	// Require a non-empty login identifier and never fall back to a shared hardcoded distinctId,
	// otherwise blank logins merge unrelated visitors into one PostHog person profile.
	if accountKey == "" {
		http.Error(w, "email or username is required", http.StatusBadRequest)
		return
	}

	userID := a.userIDForAccount(accountKey)

	// Persist the UUID in an HttpOnly cookie so later requests are attributed to the same user.
	http.SetCookie(w, &http.Cookie{
		Name: "user_id", Value: userID, Path: "/",
		HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode,
	})

	if a.posthog != nil {
		loginMethod := "email"
		if email == "" {
			loginMethod = "username"
		}
		personProps := map[string]any{}
		if email != "" {
			personProps["email"] = email
		}
		if username != "" {
			personProps["username"] = username
		}

		// "$set" attaches person properties to this distinct id, the server-side equivalent of identify().
		if err := a.posthog.Enqueue(posthog.Capture{
			DistinctId: userID,
			Event:      "user_logged_in",
			Properties: posthog.NewProperties().
				Set("login_method", loginMethod).
				Set("$set", personProps),
		}); err != nil {
			log.Printf("failed to enqueue login event: %v", err)
		}
	}

	http.Redirect(w, r, "/", http.StatusSeeOther)
}

func (a *app) logout(w http.ResponseWriter, r *http.Request) {
	if r.Method != http.MethodPost {
		http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
		return
	}

	// Only capture user_logged_out when an authenticated user session actually exists.
	if c, err := r.Cookie("user_id"); err == nil && strings.TrimSpace(c.Value) != "" && a.posthog != nil {
		if enqErr := a.posthog.Enqueue(posthog.Capture{
			DistinctId: strings.TrimSpace(c.Value),
			Event:      "user_logged_out",
		}); enqErr != nil {
			log.Printf("failed to enqueue logout event: %v", enqErr)
		}
	}

	http.SetCookie(w, &http.Cookie{
		Name: "user_id", Value: "", Path: "/", MaxAge: -1,
		HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode,
	})
	http.Redirect(w, r, "/", http.StatusSeeOther)
}

// burrito demonstrates event tracking: capture a business event with a stable
// distinct id and non-PII event properties.
func (a *app) burrito(w http.ResponseWriter, r *http.Request) {
	userId, anonymous := visitor(w, r)

	// Per-session counter kept in a cookie so the event has a changing property.
	count := 1
	if c, err := r.Cookie("burrito_count"); err == nil {
		fmt.Sscanf(c.Value, "%d", &count)
		count++
	}
	http.SetCookie(w, &http.Cookie{
		Name: "burrito_count", Value: fmt.Sprintf("%d", count), Path: "/",
		HttpOnly: true, Secure: true, SameSite: http.SameSiteLaxMode,
	})

	if a.posthog != nil {
		if err := a.posthog.Enqueue(posthog.Capture{
			DistinctId: userId,
			Event:      "burrito_considered",
			Properties: posthog.NewProperties().
				Set("total_considerations", count),
			Options: options(anonymous),
		}); err != nil {
			log.Printf("failed to enqueue burrito event: %v", err)
		}
	}

	page(w, "Burrito considered", fmt.Sprintf(`
		<p>You have considered a burrito <strong>%d</strong> time(s).</p>
		<p>A <code>burrito_considered</code> event was captured for <code>%s</code>.</p>
		<p><a href="/">Back home</a></p>`, count, html.EscapeString(userId)))
}

// dashboard demonstrates feature flag evaluation.
//
// Evaluate flags once per request with EvaluateFlags, then read individual flags
// off the returned snapshot with IsEnabled. Avoid the deprecated per-flag
// IsFeatureEnabled and GetFeatureFlag helpers.
func (a *app) dashboard(w http.ResponseWriter, r *http.Request) {
	userId, _ := visitor(w, r)

	showNewFeature := false
	if a.posthog != nil {
		flags, err := a.posthog.EvaluateFlags(posthog.EvaluateFlagsPayload{
			DistinctId: userId,
			FlagKeys:   []string{"new-dashboard-feature"},
		})
		if err != nil {
			// Flag evaluation failing should never take the page down, so log it and fall back to false.
			log.Printf("feature flag evaluation failed: %v", err)
		} else {
			showNewFeature = flags.IsEnabled("new-dashboard-feature")
		}
	}

	body := "<p>You are seeing the <strong>standard</strong> dashboard.</p>"
	if showNewFeature {
		body = "<p>You are seeing the <strong>new</strong> dashboard feature!</p>"
	}
	page(w, "Dashboard", body+fmt.Sprintf(`
		<p>Flag <code>new-dashboard-feature</code> for <code>%s</code>: <strong>%t</strong></p>
		<p><a href="/">Back home</a></p>`, html.EscapeString(userId), showNewFeature))
}

// profile demonstrates error tracking.
//
// The Go SDK captures exceptions via posthog.NewDefaultException, which is then
// enqueued like any other event. We trigger a failure, catch it, and report it
// while keeping the app serving.
func (a *app) profile(w http.ResponseWriter, r *http.Request) {
	userId, anonymous := visitor(w, r)

	var caught string
	if err := riskyOperation(); err != nil {
		caught = err.Error()
		log.Printf("profile risky_operation failed: %v", err)

		if a.posthog != nil {
			// Report the exception to PostHog error tracking. Arguments in order:
			// timestamp, distinct id, exception type (shown as the title), message.
			exception := posthog.NewDefaultException(
				time.Now(),
				userId,
				"ProfileDataError",
				caught,
			)
			exception.Options = options(anonymous)
			if enqErr := a.posthog.Enqueue(exception); enqErr != nil {
				log.Printf("failed to enqueue exception: %v", enqErr)
			}
		}
	}

	page(w, "Profile", fmt.Sprintf(`
		<p>User: <strong>%s</strong></p>
		<p>Triggered and captured an exception: <code>%s</code></p>
		<p><a href="/">Back home</a></p>`, html.EscapeString(userId), html.EscapeString(caught)))
}

func riskyOperation() error {
	return errors.New("profile data source is temporarily unavailable")
}

// page writes a minimal HTML document so the example needs no template files.
func page(w http.ResponseWriter, title, body string) {
	w.Header().Set("Content-Type", "text/html; charset=utf-8")
	fmt.Fprintf(w, `<!doctype html><html><head><meta charset="utf-8">`+
		`<title>%s</title></head><body><h1>%s</h1>%s</body></html>`, title, title, body)
}

```

---

## main.go

```go
// Command posthog-go-example is a tiny "burrito app" that mirrors the other
// PostHog example apps. Each route shows one server-side integration point:
//
//	/          home and login form
//	/login     user identification (capture with $set person properties)
//	/logout    clear the signed-in session cookie
//	/burrito   event tracking (burrito_considered)
//	/dashboard feature flags (new-dashboard-feature via EvaluateFlags)
//	/profile   error tracking (NewDefaultException)
//
// The PostHog client is created once when configured and flushed on shutdown.
package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"
)

func main() {
	// One client per process when configured. Created here, shared by every handler,
	// and closed on shutdown so queued events flush before exit.
	client, err := newPostHogClient()
	if err != nil {
		log.Fatalf("failed to create PostHog client: %v", err)
	}

	a := &app{
		posthog: client,
		users:   make(map[string]string),
	}

	mux := http.NewServeMux()
	mux.HandleFunc("/", a.home)
	mux.HandleFunc("/login", a.login)
	mux.HandleFunc("/logout", a.logout)
	mux.HandleFunc("/burrito", a.burrito)
	mux.HandleFunc("/dashboard", a.dashboard)
	mux.HandleFunc("/profile", a.profile)

	srv := &http.Server{Addr: ":8000", Handler: mux}

	// Graceful shutdown: on SIGINT or SIGTERM, stop the server and Close() the
	// PostHog client so the background batch of events is flushed before exit.
	// Close() blocks until the queue drains, and skipping it can drop events.
	stop := make(chan os.Signal, 1)
	signal.Notify(stop, syscall.SIGINT, syscall.SIGTERM)

	go func() {
		log.Println("listening on http://localhost:8000")
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("server error: %v", err)
		}
	}()

	<-stop
	log.Println("shutting down...")

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Shutdown(ctx); err != nil {
		log.Printf("graceful shutdown failed: %v", err)
	}

	// Flush and shut down the PostHog client when configured.
	if client != nil {
		if err := client.Close(); err != nil {
			log.Printf("error closing PostHog client: %v", err)
		}
	}
	log.Println("bye")
}

```

---

## posthog.go

```go
package main

import (
	"log/slog"
	"os"
	"strings"

	"github.com/posthog/posthog-go/v2"
)

// newPostHogClient builds the single process-wide PostHog client when configured.
//
// Key integration points demonstrated here:
//   - One client per process. This is called once from main and the returned client
//     is shared by every request handler. Never construct a new client per request,
//     because the SDK batches events on a background goroutine.
//   - Config from the environment. The project token and host come from env vars
//     (see .env.example) so secrets never live in source.
//   - Skip client creation when unconfigured. A missing token logs a clear warning
//     outside production and returns nil instead of initializing with a blank key.
func newPostHogClient() (posthog.Client, error) {
	// Read the project token optionally and never call posthog.NewWithConfig with an empty or fallback key,
	// so unconfigured runs skip background batching cleanly.
	projectToken := strings.TrimSpace(os.Getenv("POSTHOG_PROJECT_TOKEN"))
	if projectToken == "" {
		if os.Getenv("GO_ENV") != "production" && os.Getenv("APP_ENV") != "production" {
			slog.Warn("POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured")
		}
		return nil, nil
	}

	host := strings.TrimSpace(os.Getenv("POSTHOG_HOST"))
	if host == "" {
		host = "https://us.i.posthog.com"
	}

	// Endpoint is the ingestion and flags host. We do not set PersonalApiKey here,
	// because EvaluateFlags works against the flags endpoint with just the project token.
	return posthog.NewWithConfig(projectToken, posthog.Config{
		Endpoint: host,
	})
}

```

---

