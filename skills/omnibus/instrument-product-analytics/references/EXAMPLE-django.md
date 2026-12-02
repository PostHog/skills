# PostHog django Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/django

---

## README.md

# PostHog Django example

This is a [Django](https://djangoproject.com) example demonstrating PostHog integration with product analytics, error tracking, feature flags, and user identification.

## Features

- **Product analytics**: Track user events and behaviors
- **Error tracking**: Capture and track unhandled and handled exceptions
- **User identification**: Associate events with authenticated users via request context and auth signals
- **Feature flags**: Control feature rollouts with PostHog feature flags
- **Server-side tracking**: All tracking happens server-side with an instance-based `Posthog` client
- **Context middleware**: Automatic session and user context extraction

## Getting started

### 1. Install dependencies

```bash
pip install -r requirements.txt
```

### 2. Configure environment variables

Copy `.env.example` to `.env` in the root directory and fill in your PostHog project token:

```bash
cp .env.example .env
```

```bash
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com
```

Get your PostHog project token from your [PostHog project settings](https://app.posthog.com/project/settings). If `POSTHOG_PROJECT_TOKEN` is left unset, the app skips PostHog initialization cleanly and logs a development warning instead of failing on startup.

### 3. Run migrations

```bash
python manage.py migrate
```

### 4. Run the development server

```bash
python manage.py runserver
```

Open [http://localhost:8000](http://localhost:8000) with your browser to see the app.

## Project structure

```
django/
├── manage.py                    # Django management script
├── requirements.txt             # Python dependencies
├── .env.example                 # Environment variable template
├── .gitignore
├── posthog_example/
│   ├── __init__.py
│   ├── settings.py              # Django settings and POSTHOG_MW_CLIENT setup
│   ├── urls.py                  # URL routing
│   ├── wsgi.py                  # WSGI application
│   └── asgi.py                  # ASGI application
└── core/
    ├── __init__.py
    ├── apps.py                  # AppConfig wiring auth signals
    ├── signals.py               # user_logged_in signal for context identity
    ├── views.py                 # Views with event tracking examples
    ├── urls.py                  # App URL patterns
    └── templates/
        └── core/
            ├── base.html        # Base template
            ├── home.html        # Home and login page
            ├── burrito.html     # Burrito page with event tracking
            ├── dashboard.html   # Dashboard with feature flag example
            └── profile.html     # Profile page
```

## Key integration points

### Django settings configuration (`posthog_example/settings.py`)

```python
import atexit
import logging
import os
from posthog import Posthog

logger = logging.getLogger(__name__)

# Leave the token as None when unset rather than defaulting to a placeholder key.
POSTHOG_PROJECT_TOKEN = os.environ.get('POSTHOG_PROJECT_TOKEN')
POSTHOG_HOST = os.environ.get('POSTHOG_HOST', 'https://us.i.posthog.com')
POSTHOG_DISABLED = os.environ.get('POSTHOG_DISABLED', 'False').lower() == 'true'

_posthog_token = (POSTHOG_PROJECT_TOKEN or '').strip()
if not POSTHOG_DISABLED and _posthog_token:
    POSTHOG_MW_CLIENT = Posthog(
        _posthog_token,
        host=POSTHOG_HOST,
        enable_exception_autocapture=True,
        debug=DEBUG,
    )
    atexit.register(POSTHOG_MW_CLIENT.shutdown)
else:
    POSTHOG_MW_CLIENT = None
    if DEBUG and not POSTHOG_DISABLED:
        logger.warning(
            'POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, '
            'this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured'
        )

MIDDLEWARE = [
    # ... other middleware including AuthenticationMiddleware
]

if POSTHOG_MW_CLIENT is not None:
    MIDDLEWARE.append('posthog.integrations.django.PosthogContextMiddleware')
```

### Built-in context middleware

`PosthogContextMiddleware` wraps each request in a PostHog context and captures unhandled view exceptions using `POSTHOG_MW_CLIENT`. It extracts:

- **Session ID** from the `X-POSTHOG-SESSION-ID` header
- **Distinct ID** from the `X-POSTHOG-DISTINCT-ID` header or `str(request.user.pk)` when authenticated
- **Current URL** as `$current_url`
- **Request method** as `$request_method`

### Login signal identification (`core/signals.py`)

Because the middleware reads `request.user` before the view runs, a login POST starts out unauthenticated. Hooking `user_logged_in` updates the active request context and sets person properties via `client.set()` without putting PII on event properties:

```python
from django.conf import settings
from django.contrib.auth.signals import user_logged_in
from django.dispatch import receiver
from posthog import identify_context

@receiver(user_logged_in)
def identify_posthog_user(sender, request, user, **kwargs):
    if user is None or user.pk is None:
        return

    user_id = str(user.pk)
    identify_context(user_id)

    client = settings.POSTHOG_MW_CLIENT
    if client:
        client.set(
            distinct_id=user_id,
            properties={
                'email': user.email,
                'username': user.username,
                'is_staff': user.is_staff,
            },
        )
```

### Event tracking (`core/views.py`)

In authenticated views, the middleware has already identified the context with `request.user.pk`, so `client.capture()` needs no manual wrapper or fallback ID:

```python
from django.conf import settings
from django.contrib.auth.decorators import login_required

@login_required
def consider_burrito_view(request):
    count = request.session.get('burrito_count', 0) + 1
    request.session['burrito_count'] = count

    client = settings.POSTHOG_MW_CLIENT
    if client:
        client.capture('burrito_considered', properties={
            'total_considerations': count,
        })
```

### Feature flags (`core/views.py`)

```python
from django.conf import settings
from django.contrib.auth.decorators import login_required

@login_required
def dashboard_view(request):
    user_id = str(request.user.pk)
    client = settings.POSTHOG_MW_CLIENT

    show_new_feature = (
        client.feature_enabled(
            'new-dashboard-feature',
            distinct_id=user_id,
            person_properties={
                'email': request.user.email,
                'is_staff': request.user.is_staff,
            },
        )
        if client
        else False
    )

    return render(request, 'core/dashboard.html', {
        'show_new_feature': show_new_feature,
    })
```

### Error tracking (`core/views.py`)

Unhandled view exceptions are captured automatically by `PosthogContextMiddleware`. Handled exceptions can also be captured manually:

```python
from django.conf import settings

def trigger_error_view(request):
    try:
        risky_operation()
    except Exception as e:
        client = settings.POSTHOG_MW_CLIENT
        if client:
            client.capture_exception(e)
```

## Frontend integration (optional)

If you also initialize `posthog-js` in the browser, configure `tracing_headers` with your backend hostname so `X-POSTHOG-SESSION-ID` and `X-POSTHOG-DISTINCT-ID` are sent on requests:

```javascript
if (posthogProjectToken) {
    posthog.init(posthogProjectToken, {
        api_host: 'https://us.i.posthog.com',
        tracing_headers: [window.location.hostname],
    })
}
```

## Learn more

- [PostHog Django integration](https://posthog.com/docs/libraries/django)
- [PostHog Python SDK](https://posthog.com/docs/libraries/python)
- [PostHog documentation](https://posthog.com/docs)
- [Django documentation](https://docs.djangoproject.com/)

---

## .env.example

```example
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com
DJANGO_SECRET_KEY=your-secret-key-here
DEBUG=True

```

---

## core/__init__.py

```py
# Core app for PostHog Django example

```

---

## core/apps.py

```py
"""
Django AppConfig that wires up PostHog authentication signals on startup.

The Posthog client itself is constructed in posthog_example/settings.py as POSTHOG_MW_CLIENT.
"""

from django.apps import AppConfig


class CoreConfig(AppConfig):
    default_auto_field = 'django.db.models.BigAutoField'
    name = 'core'

    def ready(self):
        """Register the auth signal that identifies the login request context."""
        from . import signals  # noqa: F401

```

---

## core/signals.py

```py
"""PostHog identity for the login request.

The middleware reads request.user once, before any view runs. On a login request
the visitor is still anonymous at that point, so the request context has no
distinct ID, and calling login() inside the view does not change that. This
signal runs inside the login request and identifies the ambient context, so
every capture later in that same request is attributed to the user who just
logged in. Requests made after login do not need this because the middleware
sees the authenticated user from the start.
"""

from django.conf import settings
from django.contrib.auth.signals import user_logged_in
from django.dispatch import receiver
from posthog import identify_context


@receiver(user_logged_in)
def identify_posthog_user(sender, request, user, **kwargs):
    # Skip identification if the user has no primary key rather than inventing a fallback ID.
    if user is None or user.pk is None:
        return

    user_id = str(user.pk)
    identify_context(user_id)

    # Guard against missing PostHog configuration so login still works without a token.
    client = settings.POSTHOG_MW_CLIENT
    if client:
        # PII belongs in person properties via set(), never in capture() event properties.
        client.set(
            distinct_id=user_id,
            properties={
                'email': user.email,
                'username': user.username,
                'name': user.get_full_name() or user.username,
                'is_staff': user.is_staff,
                'date_joined': user.date_joined.isoformat(),
            },
        )

```

---

## core/templates/core/base.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}PostHog Django example{% endblock %}</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }
        body {
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
            line-height: 1.6;
            background-color: #f5f5f5;
            color: #333;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            padding: 20px;
        }
        nav {
            background: #1d4ed8;
            padding: 15px 20px;
            margin-bottom: 30px;
        }
        nav a {
            color: white;
            text-decoration: none;
            margin-right: 20px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        .card {
            background: white;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.1);
        }
        h1, h2, h3 {
            margin-bottom: 15px;
            color: #1d4ed8;
        }
        button, .btn {
            background: #1d4ed8;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 14px;
            display: inline-block;
            text-decoration: none;
        }
        button:hover, .btn:hover {
            background: #1e40af;
        }
        button.danger {
            background: #dc2626;
        }
        button.danger:hover {
            background: #b91c1c;
        }
        input {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 14px;
        }
        .messages {
            margin-bottom: 20px;
        }
        .message {
            padding: 10px 15px;
            border-radius: 5px;
            margin-bottom: 10px;
        }
        .message.error {
            background: #fee2e2;
            color: #dc2626;
        }
        .message.success {
            background: #d1fae5;
            color: #059669;
        }
        .feature-flag {
            background: #fef3c7;
            border: 2px dashed #f59e0b;
            padding: 15px;
            border-radius: 8px;
            margin: 20px 0;
        }
        code {
            background: #f3f4f6;
            padding: 2px 6px;
            border-radius: 3px;
            font-family: monospace;
        }
        .count {
            font-size: 48px;
            font-weight: bold;
            color: #1d4ed8;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>
<body>
    {% if user.is_authenticated %}
    <nav>
        <a href="{% url 'dashboard' %}">Dashboard</a>
        <a href="{% url 'burrito' %}">Burrito</a>
        <a href="{% url 'profile' %}">Profile</a>
        <a href="{% url 'logout' %}" style="float: right;">Logout ({{ user.username }})</a>
    </nav>
    {% endif %}

    <div class="container">
        {% if messages %}
        <div class="messages">
            {% for message in messages %}
            <div class="message {{ message.tags }}">{{ message }}</div>
            {% endfor %}
        </div>
        {% endif %}

        {% block content %}{% endblock %}
    </div>

    {% block scripts %}{% endblock %}
</body>
</html>

```

---

## core/templates/core/burrito.html

```html
{% extends 'core/base.html' %}

{% block title %}Burrito - PostHog Django example{% endblock %}

{% block content %}
<div class="card">
    <h1>Burrito consideration tracker</h1>
    <p>This page demonstrates custom event tracking with PostHog.</p>
</div>

<div class="card" style="text-align: center;">
    <h2>Times considered</h2>
    <div class="count" id="burrito-count">{{ burrito_count }}</div>
    <button onclick="considerBurrito()" style="font-size: 18px; padding: 15px 30px;">
        Consider a burrito
    </button>
</div>

<div class="card">
    <h3>How event tracking works</h3>
    <p>Each time you click the button, a <code>burrito_considered</code> event is sent to PostHog. Because <code>PosthogContextMiddleware</code> already attributes the request to the signed-in user, the view captures directly:</p>
    <pre style="background: #f3f4f6; padding: 15px; border-radius: 5px; overflow-x: auto; margin-top: 15px;"><code>client = settings.POSTHOG_MW_CLIENT
if client:
    client.capture('burrito_considered', properties={
        'total_considerations': count,
    })</code></pre>
</div>
{% endblock %}

{% block scripts %}
<script>
async function considerBurrito() {
    try {
        const response = await fetch('{% url "consider_burrito" %}', {
            method: 'POST',
            headers: {
                'X-CSRFToken': '{{ csrf_token }}',
                'Content-Type': 'application/json',
            },
        });

        const data = await response.json();

        if (data.success) {
            document.getElementById('burrito-count').textContent = data.count;
        }
    } catch (error) {
        console.error('Error:', error);
    }
}
</script>
{% endblock %}

```

---

## core/templates/core/dashboard.html

```html
{% extends 'core/base.html' %}

{% block title %}Dashboard - PostHog Django example{% endblock %}

{% block content %}
<div class="card">
    <h1>Dashboard</h1>
    <p>Welcome back, <strong>{{ user.username }}</strong>!</p>
</div>

<div class="card">
    <h2>Feature flags</h2>
    <p>Feature flags allow you to control feature rollouts and run A/B tests.</p>

    {% if show_new_feature %}
    <div class="feature-flag">
        <h3>New feature enabled!</h3>
        <p>
            This section is only visible because the <code>new-dashboard-feature</code>
            flag is enabled for your user.
        </p>
        {% if feature_config %}
        <p><strong>Feature config:</strong> {{ feature_config }}</p>
        {% endif %}
    </div>
    {% else %}
    <div style="background: #f3f4f6; padding: 15px; border-radius: 8px; margin-top: 15px;">
        <p>
            The <code>new-dashboard-feature</code> flag is not enabled for your user.
            Create this flag in your PostHog project to see it in action.
        </p>
    </div>
    {% endif %}
</div>

<div class="card">
    <h3>How feature flags work</h3>
    <pre style="background: #f3f4f6; padding: 15px; border-radius: 5px; overflow-x: auto;"><code>client = settings.POSTHOG_MW_CLIENT
if client:
    show_feature = client.feature_enabled(
        'new-dashboard-feature',
        distinct_id=str(request.user.pk),
        person_properties={
            'email': request.user.email,
            'is_staff': request.user.is_staff,
        },
    )
    config = client.get_feature_flag_payload(
        'new-dashboard-feature',
        distinct_id=str(request.user.pk),
    )</code></pre>
</div>
{% endblock %}

```

---

## core/templates/core/home.html

```html
{% extends 'core/base.html' %}

{% block title %}Login - PostHog Django example{% endblock %}

{% block content %}
<div class="card">
    <h1>PostHog Django example</h1>
    <p>Welcome! This example demonstrates PostHog integration with Django.</p>
</div>

<div class="card">
    <h2>Login</h2>
    <p>Login to see PostHog analytics in action.</p>

    <form method="post" style="margin-top: 20px;">
        {% csrf_token %}
        <input type="text" name="username" placeholder="Username" required>
        <input type="password" name="password" placeholder="Password" required>
        <button type="submit">Login</button>
    </form>

    <p style="margin-top: 15px; color: #666; font-size: 14px;">
        Tip: Create a user with <code>python manage.py createsuperuser</code>
    </p>
</div>

<div class="card">
    <h3>What this example demonstrates</h3>
    <ul style="padding-left: 20px;">
        <li><strong>User identification</strong> - Users are identified with <code>identify_context()</code> via Django's <code>user_logged_in</code> signal and person properties are set via <code>client.set()</code></li>
        <li><strong>Context middleware</strong> - <code>PosthogContextMiddleware</code> extracts session and user context automatically</li>
        <li><strong>Event tracking</strong> - Custom events captured with <code>client.capture()</code> without PII in event properties</li>
        <li><strong>Feature flags</strong> - Conditional features with <code>client.feature_enabled()</code></li>
        <li><strong>Error tracking</strong> - Exceptions captured automatically and manually with <code>client.capture_exception()</code></li>
    </ul>
</div>
{% endblock %}

```

---

## core/templates/core/profile.html

```html
{% extends 'core/base.html' %}

{% block title %}Profile - PostHog Django example{% endblock %}

{% block content %}
<div class="card">
    <h1>Profile</h1>
    <p>This page demonstrates error tracking with PostHog.</p>
</div>

<div class="card">
    <h2>User information</h2>
    <table style="width: 100%; border-collapse: collapse;">
        <tr>
            <td style="padding: 10px; border-bottom: 1px solid #eee;"><strong>Username:</strong></td>
            <td style="padding: 10px; border-bottom: 1px solid #eee;">{{ user.username }}</td>
        </tr>
        <tr>
            <td style="padding: 10px; border-bottom: 1px solid #eee;"><strong>Email:</strong></td>
            <td style="padding: 10px; border-bottom: 1px solid #eee;">{{ user.email|default:"Not set" }}</td>
        </tr>
        <tr>
            <td style="padding: 10px; border-bottom: 1px solid #eee;"><strong>Date Joined:</strong></td>
            <td style="padding: 10px; border-bottom: 1px solid #eee;">{{ user.date_joined }}</td>
        </tr>
        <tr>
            <td style="padding: 10px;"><strong>Staff Status:</strong></td>
            <td style="padding: 10px;">{{ user.is_staff|yesno:"Yes,No" }}</td>
        </tr>
    </table>
</div>

<div class="card">
    <h2>Error tracking demo</h2>
    <p>Click the buttons below to trigger different types of errors. These errors are caught and sent to PostHog.</p>

    <div style="margin-top: 20px;">
        <button class="danger" onclick="triggerError('value')">
            Trigger ValueError
        </button>
        <button class="danger" onclick="triggerError('key')" style="margin-left: 10px;">
            Trigger KeyError
        </button>
        <button class="danger" onclick="triggerError('generic')" style="margin-left: 10px;">
            Trigger Generic Error
        </button>
    </div>

    <div id="error-result" style="margin-top: 20px; display: none;"></div>
</div>

<div class="card">
    <h3>How error tracking works</h3>
    <pre style="background: #f3f4f6; padding: 15px; border-radius: 5px; overflow-x: auto;"><code>client = settings.POSTHOG_MW_CLIENT

try:
    risky_operation()
except Exception as e:
    if client:
        client.capture_exception(e)</code></pre>
</div>
{% endblock %}

{% block scripts %}
<script>
async function triggerError(errorType) {
    const resultDiv = document.getElementById('error-result');

    try {
        const response = await fetch('{% url "trigger_error" %}', {
            method: 'POST',
            headers: {
                'X-CSRFToken': '{{ csrf_token }}',
                'Content-Type': 'application/x-www-form-urlencoded',
            },
            body: 'error_type=' + errorType,
        });

        const data = await response.json();

        resultDiv.style.display = 'block';
        if (data.success) {
            resultDiv.innerHTML = '<div class="message success">No error occurred</div>';
        } else {
            resultDiv.innerHTML = `
                <div class="message error">
                    <strong>Error captured:</strong> ${data.error}<br>
                    <small>${data.message}</small>
                </div>
            `;
        }
    } catch (error) {
        resultDiv.style.display = 'block';
        resultDiv.innerHTML = `<div class="message error">Request failed: ${error}</div>`;
    }
}
</script>
{% endblock %}

```

---

## core/urls.py

```py
"""
URL configuration for the core app.

This module defines all the URL patterns for the PostHog example views.
"""

from django.urls import path
from . import views

urlpatterns = [
    # Home login page
    path('', views.home_view, name='home'),

    # Authentication
    path('logout/', views.logout_view, name='logout'),

    # Dashboard with feature flags
    path('dashboard/', views.dashboard_view, name='dashboard'),

    # Burrito example for event tracking
    path('burrito/', views.burrito_view, name='burrito'),
    path('api/burrito/consider/', views.consider_burrito_view, name='consider_burrito'),

    # Profile with error tracking
    path('profile/', views.profile_view, name='profile'),
    path('api/trigger-error/', views.trigger_error_view, name='trigger_error'),

    # Group analytics example
    path('api/group-analytics/', views.group_analytics_view, name='group_analytics'),
]

```

---

## core/views.py

```py
"""Django views demonstrating PostHog integration patterns"""

from django.conf import settings
from django.contrib import messages
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth.decorators import login_required
from django.http import JsonResponse
from django.shortcuts import redirect, render
from django.views.decorators.http import require_POST


def home_view(request):
    """Home page with login functionality"""
    if request.user.is_authenticated:
        return redirect('dashboard')

    if request.method == 'POST':
        username = (request.POST.get('username') or '').strip()
        password = request.POST.get('password') or ''

        # Reject empty credentials before authentication and omit event capture when no user resolves.
        if not username or not password:
            messages.error(request, 'Username and password are required')
            return render(request, 'core/home.html')

        user = authenticate(request, username=username, password=password)

        if user is not None:
            login(request, user)

            # The user_logged_in signal (core/signals.py) already identified this request context,
            # so a plain capture on the configured client is attributed to user.pk without PII properties.
            client = settings.POSTHOG_MW_CLIENT
            if client:
                client.capture('user_logged_in', properties={
                    'login_method': 'username',
                })

            return redirect('dashboard')
        else:
            messages.error(request, 'Invalid username or password')

    return render(request, 'core/home.html')


def logout_view(request):
    """Logout the current user"""
    # Only capture logout when an authenticated session is active, and before logout() clears it.
    if request.user.is_authenticated:
        client = settings.POSTHOG_MW_CLIENT
        if client:
            client.capture('user_logged_out')

        logout(request)

    return redirect('home')


@login_required
def dashboard_view(request):
    """Dashboard page with feature flag example"""
    user_id = str(request.user.pk)
    client = settings.POSTHOG_MW_CLIENT

    # The middleware already identified this request context from the logged-in user.
    if client:
        client.capture('dashboard_viewed', properties={
            'is_staff': request.user.is_staff,
        })

        show_new_feature = client.feature_enabled(
            'new-dashboard-feature',
            distinct_id=user_id,
            person_properties={
                'email': request.user.email,
                'is_staff': request.user.is_staff,
            },
        )
        feature_config = client.get_feature_flag_payload(
            'new-dashboard-feature',
            distinct_id=user_id,
        )
    else:
        show_new_feature = False
        feature_config = None

    context = {
        'show_new_feature': show_new_feature,
        'feature_config': feature_config,
    }

    return render(request, 'core/dashboard.html', context)


@login_required
def burrito_view(request):
    """Example page demonstrating event tracking"""
    count = request.session.get('burrito_count', 0)

    context = {
        'burrito_count': count,
    }

    return render(request, 'core/burrito.html', context)


@login_required
@require_POST
def consider_burrito_view(request):
    """API endpoint for tracking burrito considerations"""
    count = request.session.get('burrito_count', 0) + 1
    request.session['burrito_count'] = count

    client = settings.POSTHOG_MW_CLIENT
    if client:
        client.capture('burrito_considered', properties={
            'total_considerations': count,
        })

    return JsonResponse({
        'success': True,
        'count': count,
    })


@login_required
def profile_view(request):
    """Profile page with error tracking demonstration"""
    client = settings.POSTHOG_MW_CLIENT
    if client:
        client.capture('profile_viewed')

    context = {
        'user': request.user,
    }

    return render(request, 'core/profile.html', context)


@login_required
@require_POST
def trigger_error_view(request):
    """API endpoint that demonstrates error tracking"""
    error_type = request.POST.get('error_type', 'generic')
    try:
        if error_type == 'value':
            raise ValueError("Invalid value provided by user")
        elif error_type == 'key':
            data = {}
            _ = data['nonexistent_key']
        else:
            raise Exception("Something went wrong!")

    except Exception as e:
        client = settings.POSTHOG_MW_CLIENT
        if client:
            client.capture_exception(e)
            client.capture('error_triggered', properties={
                'error_type': error_type,
                'error_message': str(e),
            })

        return JsonResponse({
            'success': False,
            'error': str(e),
            'message': 'Error has been captured by PostHog',
        }, status=400)

    return JsonResponse({'success': True})


@login_required
def group_analytics_view(request):
    """Example demonstrating group analytics"""
    client = settings.POSTHOG_MW_CLIENT
    if client:
        client.group_identify(
            group_type='company',
            group_key='acme-corp',
            properties={
                'name': 'Acme Corporation',
                'plan': 'enterprise',
                'employee_count': 150,
            },
        )
        client.capture(
            'feature_used',
            properties={
                'feature_name': 'group_analytics',
            },
            groups={
                'company': 'acme-corp',
            },
        )

    return JsonResponse({
        'success': True,
        'message': 'Group analytics event captured',
    })

```

---

## manage.py

```py
#!/usr/bin/env python
"""Django's command-line utility for administrative tasks."""
import os
import sys


def main():
    """Run administrative tasks."""
    os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'posthog_example.settings')
    try:
        from django.core.management import execute_from_command_line
    except ImportError as exc:
        raise ImportError(
            "Couldn't import Django. Are you sure it's installed and "
            "available on your PYTHONPATH environment variable? Did you "
            "forget to activate a virtual environment?"
        ) from exc
    execute_from_command_line(sys.argv)


if __name__ == '__main__':
    main()

```

---

## posthog_example/__init__.py

```py
# PostHog Django example project

```

---

## posthog_example/asgi.py

```py
"""
ASGI config for PostHog example project
"""

import os

from django.core.asgi import get_asgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'posthog_example.settings')

application = get_asgi_application()

```

---

## posthog_example/settings.py

```py
"""Django settings for PostHog example project"""

import atexit
import logging
import os
from pathlib import Path

from posthog import Posthog

try:
    from dotenv import load_dotenv
    load_dotenv()
except ImportError:
    pass

logger = logging.getLogger(__name__)

BASE_DIR = Path(__file__).resolve().parent.parent

SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY', 'django-insecure-example-key-change-in-production')

DEBUG = os.environ.get('DEBUG', 'True').lower() == 'true'

ALLOWED_HOSTS = ['localhost', '127.0.0.1', 'testserver']


# Leave the token as None when unset rather than defaulting to a placeholder or empty key,
# which would either send events to a bogus token or raise ValueError during client setup.
POSTHOG_PROJECT_TOKEN = os.environ.get('POSTHOG_PROJECT_TOKEN')
POSTHOG_HOST = os.environ.get('POSTHOG_HOST', 'https://us.i.posthog.com')
POSTHOG_DISABLED = os.environ.get('POSTHOG_DISABLED', 'False').lower() == 'true'

_posthog_token = (POSTHOG_PROJECT_TOKEN or '').strip()
if not POSTHOG_DISABLED and _posthog_token:
    POSTHOG_MW_CLIENT = Posthog(
        _posthog_token,
        host=POSTHOG_HOST,
        enable_exception_autocapture=True,
        debug=DEBUG,
    )
    atexit.register(POSTHOG_MW_CLIENT.shutdown)
else:
    POSTHOG_MW_CLIENT = None
    if DEBUG and not POSTHOG_DISABLED:
        logger.warning(
            'POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, '
            'this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured'
        )


INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'core.apps.CoreConfig',
]

MIDDLEWARE = [
    'django.middleware.security.SecurityMiddleware',
    'django.contrib.sessions.middleware.SessionMiddleware',
    'django.middleware.common.CommonMiddleware',
    'django.middleware.csrf.CsrfViewMiddleware',
    'django.contrib.auth.middleware.AuthenticationMiddleware',
    'django.contrib.messages.middleware.MessageMiddleware',
    'django.middleware.clickjacking.XFrameOptionsMiddleware',
]

# Only install PosthogContextMiddleware when a configured client exists because
# process_exception falls back to module-level posthog and raises ValueError when unconfigured.
if POSTHOG_MW_CLIENT is not None:
    MIDDLEWARE.append('posthog.integrations.django.PosthogContextMiddleware')

ROOT_URLCONF = 'posthog_example.urls'

TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]

WSGI_APPLICATION = 'posthog_example.wsgi.application'

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}

AUTH_PASSWORD_VALIDATORS = [
    {'NAME': 'django.contrib.auth.password_validation.UserAttributeSimilarityValidator'},
    {'NAME': 'django.contrib.auth.password_validation.MinimumLengthValidator'},
    {'NAME': 'django.contrib.auth.password_validation.CommonPasswordValidator'},
    {'NAME': 'django.contrib.auth.password_validation.NumericPasswordValidator'},
]

LANGUAGE_CODE = 'en-us'
TIME_ZONE = 'UTC'
USE_I18N = True
USE_TZ = True

STATIC_URL = 'static/'

DEFAULT_AUTO_FIELD = 'django.db.models.BigAutoField'

```

---

## posthog_example/urls.py

```py
"""
URL configuration for PostHog example project
"""

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    # Include the core app URLs for PostHog examples
    path('', include('core.urls')),
]

```

---

## posthog_example/wsgi.py

```py
"""
WSGI config for PostHog example project
"""

import os

from django.core.wsgi import get_wsgi_application

os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'posthog_example.settings')

application = get_wsgi_application()

```

---

## requirements.txt

```txt
Django>=4.2,<5.0
posthog>=8,<9
python-dotenv>=1.0.0

```

---

