# PostHog java-spring-boot Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/java-spring-boot

---

## README.md

# PostHog Spring Boot example

This is a [Spring Boot](https://spring.io/projects/spring-boot) example demonstrating PostHog integration with product analytics, feature flags, and user identification using the server-side Java SDK.

## Features

- **Product analytics**: Track user events and behaviors
- **User identification**: Associate events with a stable UUID via person properties, while signed-out visitors get a random session UUID and personless events
- **Feature flags**: Control feature rollouts with PostHog feature flags
- **Server-side tracking**: All tracking happens server-side with the `posthog-server` SDK
- **Single client bean**: One PostHog client for the whole app when configured, flushed on shutdown

> **Note on error tracking:** the PostHog Java server SDK does not have automatic
> exception capture. This example reports failures as an explicit `error_occurred`
> event instead. Do not expect session replay or surveys from the server SDK either.

## Getting started

### 1. Configure environment variables

Copy `.env.example` to `.env` and fill in your values, then export them:

```bash
export POSTHOG_PROJECT_TOKEN=your_posthog_project_token
export POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings).

### 2. Run the app

```bash
./gradlew bootRun
```

Open [http://localhost:8000](http://localhost:8000) with your browser to see the app.

## Project structure

```
java-spring-boot/
├── build.gradle                 # Gradle build with the posthog-server dependency
├── settings.gradle
├── .env.example                 # Environment variable template
├── .gitignore
└── src/main/
    ├── resources/
    │   ├── application.properties   # Binds POSTHOG_HOST into config
    │   └── templates/               # Thymeleaf pages
    │       ├── home.html            # Home and login page
    │       ├── burrito.html         # Event tracking
    │       ├── dashboard.html       # Feature flag example
    │       └── profile.html         # Error reporting
    └── java/com/posthog/example/
        ├── Application.java         # Spring Boot entry point
        ├── config/
        │   └── PostHogConfiguration.java   # Optional singleton PostHog client bean
        └── controller/
            └── BurritoController.java      # Events, identify, flags, errors
```

## Key integration points

### PostHog client bean (config/PostHogConfiguration.java)

Read `POSTHOG_PROJECT_TOKEN` and `POSTHOG_HOST` from Spring `Environment` so secrets never live in source. When the token is missing or blank, log a warning outside `prod` and `production` profiles and return `null` rather than calling `PostHogConfig.builder("")`. When configured, expose **one client per process** with `destroyMethod = "close"` so Spring flushes queued events on shutdown.

```java
@Bean(destroyMethod = "close")
@Nullable
public PostHogInterface posthog(Environment environment) {
    String rawToken = environment.getProperty("POSTHOG_PROJECT_TOKEN");
    if (rawToken == null || rawToken.isBlank()) {
        rawToken = environment.getProperty("posthog.project-token");
    }
    String projectToken = rawToken == null ? null : rawToken.trim();

    if (projectToken == null || projectToken.isBlank()) {
        if (!environment.matchesProfiles("prod", "production")) {
            log.warn("POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured");
        }
        return null;
    }

    String rawHost = environment.getProperty("POSTHOG_HOST");
    if (rawHost == null || rawHost.isBlank()) {
        rawHost = environment.getProperty("posthog.host");
    }
    String host = (rawHost == null || rawHost.isBlank())
            ? "https://us.i.posthog.com"
            : rawHost.trim();

    PostHogConfig config = PostHogConfig.builder(projectToken).host(host).build();
    return PostHog.with(config);
}
```

### User identification (controller/BurritoController.java)

Validate login input and skip session creation and event capture when blank. Map each login account to a stable UUID in memory so `distinctId` is never raw PII, and attach `email` or `username` via `userProperty(...)` only when non-blank.

```java
String distinctId = usersByAccount.computeIfAbsent(
        accountKey.toLowerCase(Locale.ROOT),
        ignored -> UUID.randomUUID().toString());
session.setAttribute("userId", distinctId);

if (posthog != null) {
    PostHogCaptureOptions.Builder options = PostHogCaptureOptions
            .builder()
            .property("login_method", loginMethod);
    if (!trimmedEmail.isEmpty()) {
        options.userProperty("email", trimmedEmail);
    }
    if (!trimmedUsername.isEmpty()) {
        options.userProperty("username", trimmedUsername);
    }
    posthog.capture(distinctId, "user_logged_in", options.build());
}
```

### Signed-out visitors (controller/BurritoController.java)

The `visitor` helper returns the distinct id and whether the visitor is anonymous. Signed-in users keep their stable UUID from the session. For everyone else it generates a random UUID, stores it in the cookie-backed session so it is reused for the rest of the visit, and sets `$process_person_profile` to `false` on their events so PostHog does not create a person profile for them.

```java
Visitor visitor = visitor(session);

if (posthog != null) {
    PostHogCaptureOptions.Builder options = PostHogCaptureOptions
            .builder()
            .property("total_considerations", count);
    if (visitor.anonymous()) {
        options.property("$process_person_profile", false);
    }
    posthog.capture(visitor.id(), "burrito_considered", options.build());
}
```

Feature flags use the same visitor id, so flag evaluation works for anonymous visitors too.

### Event tracking (controller/BurritoController.java)

```java
Visitor visitor = visitor(session);
if (posthog != null) {
    PostHogCaptureOptions.Builder options = PostHogCaptureOptions
            .builder()
            .property("total_considerations", count);
    posthog.capture(visitor.id(), "burrito_considered", withPersonProfile(options, visitor).build());
}
```

### Feature flags (controller/BurritoController.java)

Evaluate flags once per request when `posthog != null`, then read individual flags off the snapshot. Avoid the deprecated per-flag helpers.

```java
if (posthog != null) {
    PostHogFeatureFlagEvaluations flags = posthog.evaluateFlags(userId);
    showNewFeature = flags.isEnabled("new-dashboard-feature");
}
```

### Error reporting (controller/BurritoController.java)

There is no automatic exception capture in the Java server SDK, so report failures as an explicit event:

```java
try {
    riskyOperation();
} catch (RuntimeException e) {
    if (posthog != null) {
        PostHogCaptureOptions.Builder options = PostHogCaptureOptions
                .builder()
                .property("error_type", e.getClass().getSimpleName())
                .property("error_message", e.getMessage())
                .property("source", "profile_view");
        posthog.capture(userId, "error_occurred", withPersonProfile(options, visitor).build());
    }
}
```

### Flush and shutdown

`destroyMethod = "close"` on the bean handles flushing at shutdown when PostHog is configured. If you manage the client yourself, flush and close explicitly:

```java
posthog.flush();
posthog.close();
```

## Learn more

- [PostHog Java integration](https://posthog.com/docs/libraries/java)
- [PostHog feature flags](https://posthog.com/docs/feature-flags)
- [PostHog documentation](https://posthog.com/docs)
- [Spring Boot documentation](https://spring.io/projects/spring-boot)

---

## .env.example

```example
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com

```

---

## src/main/java/com/posthog/example/Application.java

```java
package com.posthog.example;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

/**
 * Entry point for the PostHog Spring Boot example.
 *
 * <p>The integration code lives in:
 * <ul>
 *   <li>{@link com.posthog.example.config.PostHogConfiguration}, the optional singleton
 *       PostHog client bean flushed on shutdown.</li>
 *   <li>{@link com.posthog.example.controller.BurritoController}, where events,
 *       user identification, feature flags, and error reporting happen.</li>
 * </ul>
 */
@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
}

```

---

## src/main/java/com/posthog/example/config/PostHogConfiguration.java

```java
package com.posthog.example.config;

import com.posthog.server.PostHog;
import com.posthog.server.PostHogConfig;
import com.posthog.server.PostHogInterface;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.env.Environment;
import org.springframework.lang.Nullable;

/**
 * Wires a single PostHog client into the Spring context when configured.
 *
 * <p>Key integration points demonstrated here:
 * <ul>
 *   <li><b>One client per process.</b> The client is a {@code @Bean}, so Spring
 *       creates one instance and injects it everywhere. Never construct a new client per request.</li>
 *   <li><b>Config from the environment.</b> The project token and host are read
 *       from Spring {@link Environment} so secrets never live in source.</li>
 *   <li><b>Flush on shutdown.</b> {@code destroyMethod = "close"} makes Spring call
 *       {@link PostHogInterface#close()} when the context shuts down so queued
 *       events are flushed before the JVM exits.</li>
 *   <li><b>Skip initialization when unconfigured.</b> A missing token logs a warning
 *       outside production and returns {@code null} instead of building a client with an empty key.</li>
 * </ul>
 */
@Configuration
public class PostHogConfiguration {

    private static final Logger log = LoggerFactory.getLogger(PostHogConfiguration.class);

    @Bean(destroyMethod = "close")
    @Nullable
    public PostHogInterface posthog(Environment environment) {
        // Read the project token optionally and never call PostHogConfig.builder("") with a blank or fallback key,
        // so unconfigured environments skip SDK initialization cleanly.
        String rawToken = environment.getProperty("POSTHOG_PROJECT_TOKEN");
        if (rawToken == null || rawToken.isBlank()) {
            rawToken = environment.getProperty("posthog.project-token");
        }
        String projectToken = rawToken == null ? null : rawToken.trim();

        if (projectToken == null || projectToken.isBlank()) {
            if (!environment.matchesProfiles("prod", "production")) {
                log.warn("POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured");
            }
            return null;
        }

        String rawHost = environment.getProperty("POSTHOG_HOST");
        if (rawHost == null || rawHost.isBlank()) {
            rawHost = environment.getProperty("posthog.host");
        }
        String host = (rawHost == null || rawHost.isBlank())
                ? "https://us.i.posthog.com"
                : rawHost.trim();

        PostHogConfig config = PostHogConfig
                .builder(projectToken)
                .host(host)
                .build();

        return PostHog.with(config);
    }
}

```

---

## src/main/java/com/posthog/example/controller/BurritoController.java

```java
package com.posthog.example.controller;

import com.posthog.server.PostHogCaptureOptions;
import com.posthog.server.PostHogFeatureFlagEvaluations;
import com.posthog.server.PostHogInterface;
import jakarta.servlet.http.HttpSession;
import java.util.Locale;
import java.util.Map;
import java.util.UUID;
import java.util.concurrent.ConcurrentHashMap;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.lang.Nullable;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestParam;

/**
 * A tiny "burrito" app that mirrors the other PostHog example apps.
 *
 * <p>Each handler shows one integration point. The optional PostHog client is injected
 * once via constructor injection and reused across requests.
 */
@Controller
public class BurritoController {

    private static final Logger log = LoggerFactory.getLogger(BurritoController.class);

    @Nullable
    private final PostHogInterface posthog;

    private final Map<String, String> usersByAccount = new ConcurrentHashMap<>();

    public BurritoController(@Nullable PostHogInterface posthog) {
        this.posthog = posthog;
    }

    /** Home and login page. */
    @GetMapping("/")
    public String home(HttpSession session, Model model) {
        // Only signed-in users have a "userId", and anonymous visitors see the login form.
        model.addAttribute("userId", session.getAttribute("userId"));
        return "home";
    }

    /**
     * User identification.
     *
     * <p>The server SDK identifies a user by attaching person properties to a capture
     * via {@code userProperty(...)}. The {@code distinctId} is a stable UUID mapped from
     * the authenticated account and never raw PII like an email or username.
     */
    @PostMapping("/login")
    public String login(@RequestParam(required = false) String username,
                        @RequestParam(required = false) String email,
                        @RequestParam(required = false, name = "userId") String legacyAccount,
                        HttpSession session) {
        String trimmedUsername = username == null ? "" : username.trim();
        String trimmedEmail = email == null ? "" : email.trim();
        String trimmedLegacy = legacyAccount == null ? "" : legacyAccount.trim();
        String accountKey = !trimmedEmail.isEmpty()
                ? trimmedEmail
                : (!trimmedUsername.isEmpty() ? trimmedUsername : trimmedLegacy);

        // Require a non-blank login identifier and never fall back to a shared placeholder id,
        // otherwise blank submissions merge unrelated visitors into one PostHog person profile.
        if (accountKey.isEmpty()) {
            return "redirect:/";
        }

        String distinctId = usersByAccount.computeIfAbsent(
                accountKey.toLowerCase(Locale.ROOT),
                ignored -> UUID.randomUUID().toString());
        session.setAttribute("userId", distinctId);

        if (posthog != null) {
            String loginMethod = !trimmedEmail.isEmpty() ? "email" : "username";
            PostHogCaptureOptions.Builder options = PostHogCaptureOptions
                    .builder()
                    .property("login_method", loginMethod);
            if (!trimmedEmail.isEmpty()) {
                options.userProperty("email", trimmedEmail);
            }
            if (!trimmedUsername.isEmpty()) {
                options.userProperty("username", trimmedUsername);
            }
            posthog.capture(distinctId, "user_logged_in", options.build());
        }

        return "redirect:/";
    }

    @PostMapping("/logout")
    public String logout(HttpSession session) {
        Object existing = session.getAttribute("userId");
        // Only capture user_logged_out when an authenticated user session actually exists.
        if (existing != null && !existing.toString().isBlank() && posthog != null) {
            posthog.capture(existing.toString().trim(), "user_logged_out");
        }
        session.removeAttribute("userId");
        return "redirect:/";
    }

    /**
     * Event tracking.
     *
     * <p>Capture a meaningful business event with the visitor's distinct id and non-PII
     * event properties. Keep PII in person properties (see {@link #login}), not here.
     */
    @PostMapping("/burrito")
    public String considerBurrito(HttpSession session, Model model) {
        Visitor visitor = visitor(session);
        Object previous = session.getAttribute("burritoCount");
        int count = (previous == null ? 0 : (int) previous) + 1;
        session.setAttribute("burritoCount", count);

        if (posthog != null) {
            PostHogCaptureOptions.Builder options = PostHogCaptureOptions
                    .builder()
                    .property("total_considerations", count);
            posthog.capture(visitor.id(), "burrito_considered", withPersonProfile(options, visitor).build());
        }

        model.addAttribute("count", count);
        return "burrito";
    }

    /**
     * Feature flags.
     *
     * <p>Evaluate flags once per request with {@code evaluateFlags(distinctId)}, then read
     * individual flags off the returned snapshot. Avoid the deprecated per-flag helpers.
     */
    @GetMapping("/dashboard")
    public String dashboard(HttpSession session, Model model) {
        String userId = visitor(session).id();

        // evaluateFlags makes a network call, and if PostHog is slow or down it can throw.
        // Never let flag evaluation take the page down, so fall back to false on failure.
        boolean showNewFeature = false;
        if (posthog != null) {
            try {
                PostHogFeatureFlagEvaluations flags = posthog.evaluateFlags(userId);
                showNewFeature = flags.isEnabled("new-dashboard-feature");
            } catch (RuntimeException e) {
                log.warn("feature flag evaluation failed", e);
            }
        }

        model.addAttribute("showNewFeature", showNewFeature);
        return "dashboard";
    }

    /**
     * Error reporting.
     *
     * <p>Note: the PostHog Java server SDK does not have automatic exception capture, so
     * we report failures as an explicit event with the exception details. Do not promise
     * or scaffold error-tracking features the SDK does not support.
     */
    @GetMapping("/profile")
    public String profile(HttpSession session, Model model) {
        Visitor visitor = visitor(session);
        String userId = visitor.id();
        try {
            riskyOperation();
        } catch (RuntimeException e) {
            log.warn("profile risky_operation failed", e);
            if (posthog != null) {
                PostHogCaptureOptions.Builder options = PostHogCaptureOptions
                        .builder()
                        .property("error_type", e.getClass().getSimpleName())
                        .property("error_message", e.getMessage())
                        .property("source", "profile_view");
                posthog.capture(userId, "error_occurred", withPersonProfile(options, visitor).build());
            }
            model.addAttribute("error", e.getMessage());
        }
        model.addAttribute("userId", userId);
        return "profile";
    }

    private void riskyOperation() {
        throw new IllegalStateException("profile data source is temporarily unavailable");
    }

    /** The distinct id for the current request and whether the visitor is anonymous. */
    private record Visitor(String id, boolean anonymous) {}

    /**
     * Resolves the distinct id. Signed-in users keep their stable UUID (matching frontend
     * {@code identify} calls). Signed-out visitors get a random UUID kept in the session
     * so it is reused for the rest of the visit instead of sharing one fixed id across visitors.
     */
    private Visitor visitor(HttpSession session) {
        Object userId = session.getAttribute("userId");
        if (userId != null && !userId.toString().isBlank()) {
            return new Visitor(userId.toString().trim(), false);
        }
        Object anonymousId = session.getAttribute("anonymousId");
        if (anonymousId == null || anonymousId.toString().isBlank()) {
            anonymousId = UUID.randomUUID().toString();
            session.setAttribute("anonymousId", anonymousId);
        }
        return new Visitor(anonymousId.toString().trim(), true);
    }

    /**
     * Anonymous events set {@code $process_person_profile} to false so PostHog does not
     * create a person profile for the visitor.
     */
    private PostHogCaptureOptions.Builder withPersonProfile(PostHogCaptureOptions.Builder options, Visitor visitor) {
        return visitor.anonymous() ? options.property("$process_person_profile", false) : options;
    }
}

```

---

## src/main/resources/application.properties

```properties
# PostHog configuration.
# Set POSTHOG_PROJECT_TOKEN in the environment (see .env.example) to enable PostHog.
posthog.host=${POSTHOG_HOST:https://us.i.posthog.com}

# Do not cache Thymeleaf templates during local development.
spring.thymeleaf.cache=false
server.port=8000

```

---

## src/main/resources/templates/burrito.html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head><title>Burrito considered</title></head>
<body>
  <h1>🌯 Burrito considered</h1>
  <p>You have considered a burrito <strong th:text="${count}">0</strong> time(s).</p>
  <p>A <code>burrito_considered</code> event was sent to PostHog.</p>
  <a href="/">Back home</a>
</body>
</html>

```

---

## src/main/resources/templates/dashboard.html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head><title>Dashboard</title></head>
<body>
  <h1>Dashboard</h1>
  <p th:if="${showNewFeature}">✨ The <code>new-dashboard-feature</code> flag is enabled for you.</p>
  <p th:unless="${showNewFeature}">The <code>new-dashboard-feature</code> flag is off for you.</p>
  <a href="/">Back home</a>
</body>
</html>

```

---

## src/main/resources/templates/home.html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head><title>PostHog Spring Boot example</title></head>
<body>
  <h1>🌯 Burrito app</h1>

  <div th:if="${userId}">
    <p>Logged in with user ID <strong th:text="${userId}">user</strong>.</p>
    <form method="post" action="/logout">
      <button type="submit">Log out</button>
    </form>
  </div>

  <form th:unless="${userId}" method="post" action="/login">
    <p>Log in to identify yourself with PostHog:</p>
    <input name="username" placeholder="username" required />
    <input name="email" placeholder="email (optional)" type="email" />
    <button type="submit">Log in</button>
  </form>

  <ul>
    <li><a href="/dashboard">Dashboard (feature flag)</a></li>
    <li><a href="/profile">Profile (error reporting)</a></li>
  </ul>
  <form method="post" action="/burrito">
    <button type="submit">Consider a burrito (track event)</button>
  </form>
</body>
</html>

```

---

## src/main/resources/templates/profile.html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head><title>Profile</title></head>
<body>
  <h1>Profile</h1>
  <p th:if="${error}">Something went wrong: <strong th:text="${error}">error</strong>.</p>
  <p th:if="${error}">An <code>error_occurred</code> event was sent to PostHog.</p>
  <a href="/">Back home</a>
</body>
</html>

```

---

