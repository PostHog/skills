# PostHog flask Example Project

Repository: https://github.com/PostHog/context-mill
Path: example-apps/flask

---

## README.md

# PostHog Flask Example

A Flask application demonstrating PostHog integration for analytics, feature flags, and error tracking.

## Features

- User registration and authentication with Flask-Login
- SQLite database persistence with Flask-SQLAlchemy
- Instance-based `Posthog` client registered via `PosthogFlaskIntegration`
- User identification via request context and person properties via `set()`
- Custom event tracking without PII in event properties
- Feature flags with payload support
- Automatic and manual error tracking

## Quick Start

1. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Copy the environment file and configure your project token:
   ```bash
   cp .env.example .env
   # Edit .env and set POSTHOG_PROJECT_TOKEN
   ```

4. Run the application:
   ```bash
   python run.py
   ```

5. Open http://localhost:5001 and either:
   - Login with default credentials: `admin@example.com` / `admin`
   - Or click "Sign up here" to create a new account

## PostHog Integration Points

### Application Factory (`app/__init__.py`)

`Posthog` and `PosthogFlaskIntegration` are initialized once in `create_app()` before blueprint registration when `POSTHOG_PROJECT_TOKEN` is configured:

```python
import atexit
from posthog import Posthog, identify_context
from posthog.integrations.flask import PosthogFlaskIntegration

token = (app.config.get("POSTHOG_PROJECT_TOKEN") or "").strip()
if not app.config["POSTHOG_DISABLED"] and token:
    posthog_client = Posthog(
        token,
        host=app.config["POSTHOG_HOST"],
        enable_exception_autocapture=True,
        debug=app.config["DEBUG"],
    )
    PosthogFlaskIntegration(app, client=posthog_client)
    atexit.register(posthog_client.shutdown)
    app.extensions["posthog"] = posthog_client
else:
    app.extensions["posthog"] = None
```

### User Registration and Login (`app/main/routes.py`)

Users are identified by their stable numeric primary key, and PII such as email stays in person properties via `set()`:

```python
posthog_client = current_app.extensions.get("posthog")
if posthog_client:
    user_id = str(user.id)
    with new_context(client=posthog_client):
        identify_context(user_id)
        posthog_client.set(
            distinct_id=user_id,
            properties={
                "email": user.email,
                "is_staff": user.is_staff,
                "date_joined": user.date_joined.isoformat(),
            },
        )
        posthog_client.capture("user_logged_in", properties={"login_method": "password"})
```

### Event Tracking

Custom events are captured using the shared `Posthog` client:

```python
posthog_client = current_app.extensions.get("posthog")
if posthog_client:
    identify_context(str(current_user.id))
    posthog_client.capture(
        "burrito_considered",
        properties={"total_considerations": burrito_count},
    )
```

### Feature Flags

The dashboard demonstrates feature flag evaluation:

```python
posthog_client = current_app.extensions.get("posthog")
if posthog_client:
    show_new_feature = posthog_client.feature_enabled(
        "new-dashboard-feature",
        str(current_user.id),
        person_properties={"email": current_user.email, "is_staff": current_user.is_staff},
    )
    feature_config = posthog_client.get_feature_flag_payload(
        "new-dashboard-feature", str(current_user.id)
    )
```

### Error Tracking

Unhandled route exceptions are captured automatically by `PosthogFlaskIntegration`. Handled exceptions in critical operations can also be captured explicitly (`app/api/routes.py`):

```python
try:
    result = process_payment()
except Exception as e:
    posthog_client = current_app.extensions.get("posthog")
    if posthog_client:
        identify_context(str(current_user.id))
        event_id = posthog_client.capture_exception(e)
    else:
        event_id = None

    return jsonify(
        {
            "error": "Operation failed",
            "error_id": event_id,
            "message": f"Error captured in PostHog. Reference ID: {event_id}",
        }
    ), 500
```

The `/api/test-error` and `/api/trigger-error` endpoints demonstrate manual exception capture.

## Project Structure

```
example-apps/flask/
├── app/
│   ├── __init__.py              # Application factory and PosthogFlaskIntegration
│   ├── config.py                # Configuration classes
│   ├── extensions.py            # Extension instances
│   ├── models.py                # User model (SQLAlchemy)
│   ├── main/
│   │   ├── __init__.py          # Main blueprint
│   │   └── routes.py            # View functions
│   ├── templates/               # HTML templates
│   └── api/
│       ├── __init__.py          # API blueprint
│       └── routes.py            # API endpoints
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── run.py                       # Entry point
```

---

## .env.example

```example
POSTHOG_PROJECT_TOKEN=
POSTHOG_HOST=https://us.i.posthog.com
FLASK_SECRET_KEY=your-secret-key-here
FLASK_DEBUG=True
POSTHOG_DISABLED=False

```

---

## app/__init__.py

```py
"""Flask application factory."""

import atexit

from flask import Flask, jsonify, render_template, request
from flask_login import current_user
from posthog import Posthog, identify_context
from posthog.integrations.flask import PosthogFlaskIntegration

from app.config import config
from app.extensions import db, login_manager


def create_app(config_name="default"):
    """Application factory."""
    app = Flask(__name__)
    app.config.from_object(config[config_name])

    # Initialize extensions
    db.init_app(app)
    login_manager.init_app(app)

    # Construct the PostHog client before blueprint registration only when a real token is configured,
    # leaving app.extensions["posthog"] as None instead of passing an empty or placeholder key.
    token = (app.config.get("POSTHOG_PROJECT_TOKEN") or "").strip()
    if not app.config["POSTHOG_DISABLED"] and token:
        posthog_client = Posthog(
            token,
            host=app.config["POSTHOG_HOST"],
            enable_exception_autocapture=True,
            debug=app.config["DEBUG"],
        )
        PosthogFlaskIntegration(app, client=posthog_client)
        atexit.register(posthog_client.shutdown)
        app.extensions["posthog"] = posthog_client
    else:
        app.extensions["posthog"] = None
        if not app.config["POSTHOG_DISABLED"] and app.config["DEBUG"]:
            app.logger.warning(
                "POSTHOG_PROJECT_TOKEN variable required by PostHog is missing or un-configured, "
                "this causes events to be silently missed. This error stops appearing once POSTHOG_PROJECT_TOKEN is configured"
            )

    @app.before_request
    def identify_authenticated_request():
        # Only identify the request context when a signed-in user exists, never with a shared fallback ID.
        if current_user.is_authenticated:
            identify_context(str(current_user.id))

    # Import models after db is initialized
    from app.models import User

    # User loader for Flask-Login
    @login_manager.user_loader
    def load_user(user_id):
        return User.get_by_id(user_id)

    # Error page renderers (PosthogFlaskIntegration already captures unhandled route exceptions)
    @app.errorhandler(404)
    def page_not_found(e):
        if request.path.startswith("/api/"):
            return jsonify({"error": "Not found"}), 404
        return render_template("errors/404.html"), 404

    @app.errorhandler(500)
    def internal_server_error(e):
        if request.path.startswith("/api/"):
            return jsonify({"error": "Internal server error"}), 500
        return render_template("errors/500.html"), 500

    # Register blueprints after PostHog initialization
    from app.api import api_bp
    from app.main import main_bp

    app.register_blueprint(main_bp)
    app.register_blueprint(api_bp, url_prefix="/api")

    # Create database tables and seed default admin user
    with app.app_context():
        db.create_all()
        if not User.get_by_email("admin@example.com"):
            User.create_user(
                email="admin@example.com",
                password="admin",
                is_staff=True,
            )

    return app

```

---

## app/api/__init__.py

```py
"""API blueprint registration."""

from flask import Blueprint

api_bp = Blueprint("api", __name__)

from app.api import routes  # noqa: E402, F401

```

---

## app/api/routes.py

```py
"""API endpoints demonstrating PostHog integration patterns."""

from flask import current_app, jsonify, request, session
from flask_login import current_user, login_required
from posthog import identify_context

from app.api import api_bp


@api_bp.route("/burrito/consider", methods=["POST"])
@login_required
def consider_burrito():
    """Track burrito consideration event."""
    burrito_count = session.get("burrito_count", 0) + 1
    session["burrito_count"] = burrito_count

    posthog_client = current_app.extensions.get("posthog")
    if posthog_client:
        identify_context(str(current_user.id))
        posthog_client.capture(
            "burrito_considered",
            properties={"total_considerations": burrito_count},
        )

    return jsonify({"success": True, "count": burrito_count})


@api_bp.route("/trigger-error", methods=["POST"])
@login_required
def trigger_error():
    """Trigger different error types for testing error tracking."""
    error_messages = {
        "value": "Invalid value provided",
        "key": "Missing required key",
        "generic": "Generic test error",
    }

    error_type = request.form.get("error_type", "generic")
    safe_error_type = error_type if error_type in error_messages else "generic"
    error_message = error_messages[safe_error_type]

    try:
        if safe_error_type == "value":
            raise ValueError(error_message)
        elif safe_error_type == "key":
            raise KeyError("missing_key")
        else:
            raise Exception(error_message)
    except Exception as e:
        posthog_client = current_app.extensions.get("posthog")
        if posthog_client:
            identify_context(str(current_user.id))
            posthog_client.capture_exception(e)
            posthog_client.capture(
                "error_triggered",
                properties={
                    "error_type": safe_error_type,
                    "error_message": error_message,
                },
            )

        return jsonify(
            {
                "success": True,
                "message": "Error captured in PostHog",
                "error": error_message,
            }
        )


@api_bp.route("/test-error", methods=["POST"])
@login_required
def test_error():
    """Test endpoint demonstrating manual exception capture in PostHog."""
    should_capture = request.args.get("capture", "true").lower() == "true"

    try:
        raise Exception("Test exception from critical operation")
    except Exception as e:
        if should_capture:
            posthog_client = current_app.extensions.get("posthog")
            if posthog_client:
                identify_context(str(current_user.id))
                event_id = posthog_client.capture_exception(e)
            else:
                event_id = None

            return jsonify(
                {
                    "error": "Operation failed",
                    "error_id": event_id,
                    "message": f"Error captured in PostHog. Reference ID: {event_id}",
                }
            ), 500

        return jsonify({"error": str(e)}), 500

```

---

## app/config.py

```py
"""Flask application configuration."""

import os
from dotenv import load_dotenv

load_dotenv()


class Config:
    """Base configuration."""

    SECRET_KEY = os.environ.get("FLASK_SECRET_KEY", "dev-secret-key-change-in-production")

    # Database configuration (SQLite like Django example)
    SQLALCHEMY_DATABASE_URI = os.environ.get("DATABASE_URL", "sqlite:///db.sqlite3")
    SQLALCHEMY_TRACK_MODIFICATIONS = False

    # Leave the PostHog token as None when unset rather than defaulting to an empty or placeholder key,
    # so create_app() skips SDK initialization cleanly when PostHog is unconfigured.
    POSTHOG_PROJECT_TOKEN = os.environ.get("POSTHOG_PROJECT_TOKEN")
    POSTHOG_HOST = os.environ.get("POSTHOG_HOST", "https://us.i.posthog.com")
    POSTHOG_DISABLED = os.environ.get("POSTHOG_DISABLED", "False").lower() == "true"


class DevelopmentConfig(Config):
    """Development configuration."""

    DEBUG = True


class ProductionConfig(Config):
    """Production configuration."""

    DEBUG = False


config = {
    "development": DevelopmentConfig,
    "production": ProductionConfig,
    "default": DevelopmentConfig,
}

```

---

## app/extensions.py

```py
"""Flask extensions initialized without binding to app."""

from flask_login import LoginManager
from flask_sqlalchemy import SQLAlchemy

db = SQLAlchemy()

login_manager = LoginManager()
login_manager.login_view = "main.home"
login_manager.login_message = "Please log in to access this page."

```

---

## app/main/__init__.py

```py
"""Main blueprint registration."""

from flask import Blueprint

main_bp = Blueprint("main", __name__, template_folder="../templates")

from app.main import routes  # noqa: E402, F401

```

---

## app/main/routes.py

```py
"""Core view functions demonstrating PostHog integration patterns."""

from flask import current_app, flash, redirect, render_template, request, session, url_for
from flask_login import current_user, login_required, login_user, logout_user
from posthog import identify_context, new_context

from app.main import main_bp
from app.models import User


@main_bp.route("/", methods=["GET", "POST"])
def home():
    """Home and login page."""
    if current_user.is_authenticated:
        return redirect(url_for("main.dashboard"))

    if request.method == "POST":
        email = (request.form.get("email") or "").strip()
        password = request.form.get("password") or ""

        # Reject empty credentials before authentication and omit analytics calls when no user resolves.
        if not email or not password:
            flash("Email and password are required", "error")
            return render_template("home.html")

        user = User.authenticate(email, password)
        if user:
            login_user(user)

            posthog_client = current_app.extensions.get("posthog")
            if posthog_client:
                user_id = str(user.id)
                with new_context(client=posthog_client):
                    identify_context(user_id)
                    # PII belongs in person properties via set(), never in event properties.
                    posthog_client.set(
                        distinct_id=user_id,
                        properties={
                            "email": user.email,
                            "is_staff": user.is_staff,
                            "date_joined": user.date_joined.isoformat(),
                        },
                    )
                    posthog_client.capture(
                        "user_logged_in",
                        properties={"login_method": "password"},
                    )

            return redirect(url_for("main.dashboard"))

        flash("Invalid email or password", "error")

    return render_template("home.html")


@main_bp.route("/signup", methods=["GET", "POST"])
def signup():
    """User registration page."""
    if current_user.is_authenticated:
        return redirect(url_for("main.dashboard"))

    if request.method == "POST":
        email = (request.form.get("email") or "").strip()
        password = request.form.get("password") or ""
        password_confirm = request.form.get("password_confirm") or ""

        # Validate signup input before creating a user so invalid submissions never emit analytics.
        if not email or not password:
            flash("Email and password are required", "error")
        elif password != password_confirm:
            flash("Passwords do not match", "error")
        elif User.get_by_email(email):
            flash("Email already registered", "error")
        else:
            user = User.create_user(
                email=email,
                password=password,
                is_staff=False,
            )

            posthog_client = current_app.extensions.get("posthog")
            if posthog_client:
                user_id = str(user.id)
                with new_context(client=posthog_client):
                    identify_context(user_id)
                    posthog_client.set(
                        distinct_id=user_id,
                        properties={
                            "email": user.email,
                            "is_staff": user.is_staff,
                            "date_joined": user.date_joined.isoformat(),
                        },
                    )
                    posthog_client.capture(
                        "user_signed_up",
                        properties={"signup_method": "form"},
                    )

            login_user(user)
            flash("Account created successfully!", "success")
            return redirect(url_for("main.dashboard"))

    return render_template("signup.html")


@main_bp.route("/logout")
@login_required
def logout():
    """Logout and capture event."""
    # Capture logout while current_user is still authenticated and before logout_user() clears the session.
    posthog_client = current_app.extensions.get("posthog")
    if posthog_client:
        identify_context(str(current_user.id))
        posthog_client.capture("user_logged_out")

    logout_user()
    return redirect(url_for("main.home"))


@main_bp.route("/dashboard")
@login_required
def dashboard():
    """Dashboard with feature flag demonstration."""
    user_id = str(current_user.id)
    posthog_client = current_app.extensions.get("posthog")

    if posthog_client:
        identify_context(user_id)
        posthog_client.capture(
            "dashboard_viewed",
            properties={"is_staff": current_user.is_staff},
        )
        show_new_feature = posthog_client.feature_enabled(
            "new-dashboard-feature",
            user_id,
            person_properties={
                "email": current_user.email,
                "is_staff": current_user.is_staff,
            },
        )
        feature_config = posthog_client.get_feature_flag_payload(
            "new-dashboard-feature", user_id
        )
    else:
        show_new_feature = False
        feature_config = None

    return render_template(
        "dashboard.html",
        show_new_feature=show_new_feature,
        feature_config=feature_config,
    )


@main_bp.route("/burrito")
@login_required
def burrito():
    """Burrito consideration tracker page."""
    burrito_count = session.get("burrito_count", 0)
    return render_template("burrito.html", burrito_count=burrito_count)


@main_bp.route("/profile")
@login_required
def profile():
    """User profile page."""
    posthog_client = current_app.extensions.get("posthog")
    if posthog_client:
        identify_context(str(current_user.id))
        posthog_client.capture("profile_viewed")

    return render_template("profile.html")

```

---

## app/models.py

```py
"""User model with SQLite persistence (similar to Django's auth.User)."""

from datetime import datetime, timezone

from flask_login import UserMixin
from werkzeug.security import check_password_hash, generate_password_hash

from app.extensions import db


class User(UserMixin, db.Model):
    """User model with SQLite persistence."""

    __tablename__ = "users"

    id = db.Column(db.Integer, primary_key=True)
    email = db.Column(db.String(254), unique=True, nullable=False)
    password_hash = db.Column(db.String(256), nullable=False)
    is_staff = db.Column(db.Boolean, default=False)
    is_active = db.Column(db.Boolean, default=True)
    date_joined = db.Column(db.DateTime, default=lambda: datetime.now(timezone.utc))

    def set_password(self, password):
        """Hash and set the user's password."""
        self.password_hash = generate_password_hash(password)

    def check_password(self, password):
        """Verify the password against the hash."""
        return check_password_hash(self.password_hash, password)

    @classmethod
    def create_user(cls, email, password, is_staff=False):
        """Create and save a new user."""
        user = cls(email=email, is_staff=is_staff)
        # nosemgrep: python.django.security.audit.unvalidated-password.unvalidated-password
        user.set_password(password)
        db.session.add(user)
        db.session.commit()
        return user

    @classmethod
    def get_by_id(cls, user_id):
        """Get user by ID."""
        return cls.query.get(int(user_id))

    @classmethod
    def get_by_email(cls, email):
        """Get user by email."""
        return cls.query.filter_by(email=email).first()

    @classmethod
    def authenticate(cls, email, password):
        """Authenticate user with email and password."""
        user = cls.get_by_email(email)
        if user and user.check_password(password):
            return user
        return None

    def __repr__(self):
        return f"<User {self.email}>"

```

---

## app/templates/base.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>{% block title %}PostHog Flask Example{% endblock %}</title>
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
        pre {
            background: #1e293b;
            color: #e2e8f0;
            padding: 16px;
            border-radius: 8px;
            overflow-x: auto;
            font-size: 13px;
        }
        .count {
            font-size: 48px;
            font-weight: bold;
            color: #1d4ed8;
            text-align: center;
            padding: 20px;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 16px 0;
        }
        th, td {
            padding: 12px;
            text-align: left;
            border-bottom: 1px solid #eee;
        }
        th {
            background: #f8fafc;
            font-weight: 600;
        }
    </style>
</head>
<body>
    {% if current_user.is_authenticated %}
    <nav>
        <a href="{{ url_for('main.dashboard') }}">Dashboard</a>
        <a href="{{ url_for('main.burrito') }}">Burrito</a>
        <a href="{{ url_for('main.profile') }}">Profile</a>
        <a href="{{ url_for('main.logout') }}" style="float: right;">Logout ({{ current_user.email }})</a>
    </nav>
    {% endif %}

    <div class="container">
        {% with messages = get_flashed_messages(with_categories=true) %}
            {% if messages %}
            <div class="messages">
                {% for category, message in messages %}
                <div class="message {{ category }}">{{ message }}</div>
                {% endfor %}
            </div>
            {% endif %}
        {% endwith %}

        {% block content %}{% endblock %}
    </div>

    {% block scripts %}{% endblock %}
</body>
</html>

```

---

## app/templates/burrito.html

```html
{% extends "base.html" %}

{% block title %}Burrito - PostHog Flask Example{% endblock %}

{% block content %}
<div class="card">
    <h1>Burrito Consideration Tracker</h1>
    <p>This page demonstrates custom event tracking with PostHog.</p>

    <div class="count" id="burrito-count">{{ burrito_count }}</div>
    <p style="text-align: center; color: #666;">Times you've considered a burrito</p>

    <div style="text-align: center; margin-top: 20px;">
        <button onclick="considerBurrito()">Consider a Burrito</button>
    </div>
</div>

<div class="card">
    <h3>Code Example</h3>
    <pre>
posthog_client = current_app.extensions.get('posthog')
if posthog_client:
    identify_context(str(current_user.id))
    posthog_client.capture(
        'burrito_considered',
        properties={'total_considerations': burrito_count},
    )</pre>
</div>
{% endblock %}

{% block scripts %}
<script>
async function considerBurrito() {
    try {
        const response = await fetch('/api/burrito/consider', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            }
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

## app/templates/dashboard.html

```html
{% extends "base.html" %}

{% block title %}Dashboard - PostHog Flask Example{% endblock %}

{% block content %}
<div class="card">
    <h1>Dashboard</h1>
    <p>Welcome back, {{ current_user.email }}!</p>
</div>

<div class="card">
    <h2>Feature Flags</h2>

    {% if show_new_feature %}
    <div class="feature-flag">
        <strong>New Feature Enabled!</strong>
        <p>You're seeing this because the <code>new-dashboard-feature</code> flag is enabled for you.</p>
        {% if feature_config %}
        <p><strong>Feature Configuration:</strong></p>
        <pre>{{ feature_config | tojson(indent=2) }}</pre>
        {% endif %}
    </div>
    {% else %}
    <p>The <code>new-dashboard-feature</code> flag is not enabled for your account.</p>
    {% endif %}

    <h3 style="margin-top: 20px;">Code Example</h3>
    <pre>
posthog_client = current_app.extensions.get('posthog')
if posthog_client:
    show_new_feature = posthog_client.feature_enabled(
        'new-dashboard-feature',
        str(current_user.id),
        person_properties={
            'email': current_user.email,
            'is_staff': current_user.is_staff,
        },
    )
    feature_config = posthog_client.get_feature_flag_payload(
        'new-dashboard-feature',
        str(current_user.id),
    )</pre>
</div>
{% endblock %}

```

---

## app/templates/errors/404.html

```html
{% extends "base.html" %}

{% block title %}404 - Page Not Found{% endblock %}

{% block content %}
<div class="card" style="text-align: center; padding: 60px 20px;">
    <h1 style="font-size: 72px; color: #dc2626; margin-bottom: 10px;">404</h1>
    <h2 style="color: #333; margin-bottom: 20px;">Page Not Found</h2>
    <p style="font-size: 18px; color: #666; margin-bottom: 30px;">
        The page you're looking for doesn't exist or has been moved.
    </p>

    {% if error_id %}
    <div style="background: #fef3c7; border: 1px solid #fbbf24; border-radius: 8px; padding: 15px; margin: 30px 0;">
        <p style="color: #92400e; margin-bottom: 5px; font-weight: 600;">Error Reference ID:</p>
        <code style="background: #fff; padding: 5px 10px; border-radius: 4px; font-family: monospace; color: #1e40af;">{{ error_id }}</code>
        <p style="color: #92400e; margin-top: 10px; font-size: 14px;">
            Share this ID with support if you need assistance.
        </p>
    </div>
    {% endif %}

    <div style="margin-top: 40px;">
        <a href="{{ url_for('main.home') }}" class="btn" style="margin-right: 10px;">Go to Home</a>
        {% if current_user.is_authenticated %}
        <a href="{{ url_for('main.dashboard') }}" class="btn">Go to Dashboard</a>
        {% endif %}
    </div>
</div>
{% endblock %}

```

---

## app/templates/errors/500.html

```html
{% extends "base.html" %}

{% block title %}500 - Internal Server Error{% endblock %}

{% block content %}
<div class="card" style="text-align: center; padding: 60px 20px;">
    <h1 style="font-size: 72px; color: #dc2626; margin-bottom: 10px;">500</h1>
    <h2 style="color: #333; margin-bottom: 20px;">Internal Server Error</h2>
    <p style="font-size: 18px; color: #666; margin-bottom: 30px;">
        Something went wrong on our end. We've been notified and are looking into it.
    </p>

    {% if error_id %}
    <div style="background: #fef3c7; border: 1px solid #fbbf24; border-radius: 8px; padding: 15px; margin: 30px 0;">
        <p style="color: #92400e; margin-bottom: 5px; font-weight: 600;">Error Reference ID:</p>
        <code style="background: #fff; padding: 5px 10px; border-radius: 4px; font-family: monospace; color: #1e40af;">{{ error_id }}</code>
        <p style="color: #92400e; margin-top: 10px; font-size: 14px;">
            Share this ID with support if you need assistance. This error has been logged in PostHog.
        </p>
    </div>
    {% endif %}

    {% if error and config.DEBUG %}
    <div style="background: #fee2e2; border: 1px solid #dc2626; border-radius: 8px; padding: 15px; margin: 30px 0; text-align: left;">
        <p style="color: #7f1d1d; margin-bottom: 5px; font-weight: 600;">Debug Information:</p>
        <code style="background: #fff; padding: 10px; border-radius: 4px; font-family: monospace; color: #dc2626; display: block; overflow-x: auto;">{{ error }}</code>
    </div>
    {% endif %}

    <div style="margin-top: 40px;">
        <a href="{{ url_for('main.home') }}" class="btn" style="margin-right: 10px;">Go to Home</a>
        {% if current_user.is_authenticated %}
        <a href="{{ url_for('main.dashboard') }}" class="btn">Go to Dashboard</a>
        {% endif %}
    </div>
</div>
{% endblock %}

```

---

## app/templates/home.html

```html
{% extends "base.html" %}

{% block title %}Login - PostHog Flask Example{% endblock %}

{% block content %}
<div class="card">
    <h1>Welcome to PostHog Flask Example</h1>
    <p>This example demonstrates how to integrate PostHog with a Flask application.</p>

    <form method="POST">
        <label for="email">Email</label>
        <input type="email" id="email" name="email" required>

        <label for="password">Password</label>
        <input type="password" id="password" name="password" required>

        <button type="submit">Login</button>
    </form>

    <p style="margin-top: 16px; font-size: 14px; color: #666;">
        Don't have an account? <a href="{{ url_for('main.signup') }}">Sign up here</a>
    </p>
    <p style="font-size: 14px; color: #666;">
        <strong>Tip:</strong> Default credentials are admin@example.com/admin
    </p>
</div>

<div class="card">
    <h2>Features Demonstrated</h2>
    <ul style="margin-left: 20px; color: #666;">
        <li>User registration and identification</li>
        <li>Event tracking</li>
        <li>Feature flags</li>
        <li>Error tracking</li>
        <li>Group analytics</li>
    </ul>
</div>
{% endblock %}

```

---

## app/templates/profile.html

```html
{% extends "base.html" %}

{% block title %}Profile - PostHog Flask Example{% endblock %}

{% block content %}
<div class="card">
    <h1>Your Profile</h1>
    <p>This page demonstrates error tracking with PostHog.</p>

    <table>
        <tr>
            <th>Email</th>
            <td>{{ current_user.email }}</td>
        </tr>
        <tr>
            <th>Date Joined</th>
            <td>{{ current_user.date_joined.strftime('%Y-%m-%d %H:%M') }}</td>
        </tr>
        <tr>
            <th>Staff Status</th>
            <td>{{ 'Yes' if current_user.is_staff else 'No' }}</td>
        </tr>
    </table>
</div>

<div class="card">
    <h2>Error Tracking Demo</h2>
    <p>Click a button to trigger an error and see it captured in PostHog:</p>

    <div style="margin: 20px 0;">
        <button class="danger" onclick="triggerError('value')">
            Trigger ValueError
        </button>
        <button class="danger" onclick="triggerError('key')">
            Trigger KeyError
        </button>
        <button class="danger" onclick="triggerError('generic')">
            Trigger Generic Error
        </button>
    </div>

    <div id="error-result" style="display: none;" class="message"></div>
</div>

<div class="card">
    <h3>Code Example</h3>
    <pre>
try:
    raise ValueError('Invalid value provided')
except Exception as e:
    posthog_client = current_app.extensions.get('posthog')
    if posthog_client:
        identify_context(str(current_user.id))
        posthog_client.capture_exception(e)
        posthog_client.capture('error_triggered', properties={
            'error_type': 'value',
            'error_message': str(e),
        })</pre>
</div>
{% endblock %}

{% block scripts %}
<script>
async function triggerError(errorType) {
    const resultDiv = document.getElementById('error-result');
    try {
        const formData = new FormData();
        formData.append('error_type', errorType);

        const response = await fetch('/api/trigger-error', {
            method: 'POST',
            body: formData
        });
        const data = await response.json();

        resultDiv.style.display = 'block';
        resultDiv.className = 'message ' + (data.success ? 'success' : 'error');
        resultDiv.textContent = data.message + ': ' + data.error;
    } catch (error) {
        console.error('Error:', error);
        resultDiv.style.display = 'block';
        resultDiv.className = 'message error';
        resultDiv.textContent = 'Request failed: ' + error.message;
    }
}
</script>
{% endblock %}

```

---

## app/templates/signup.html

```html
{% extends "base.html" %}

{% block title %}Sign Up - PostHog Flask Example{% endblock %}

{% block content %}
<div class="card">
    <h1>Create an Account</h1>
    <p>Sign up to explore the PostHog Flask integration example.</p>

    <form method="POST">
        <label for="email">Email *</label>
        <input type="email" id="email" name="email" required>

        <label for="password">Password *</label>
        <input type="password" id="password" name="password" required>

        <label for="password_confirm">Confirm Password *</label>
        <input type="password" id="password_confirm" name="password_confirm" required>

        <button type="submit">Sign Up</button>
    </form>

    <p style="margin-top: 16px; font-size: 14px; color: #666;">
        Already have an account? <a href="{{ url_for('main.home') }}">Login here</a>
    </p>
</div>

<div class="card">
    <h2>PostHog Integration</h2>
    <p>When you sign up, the following PostHog actions run:</p>
    <ul style="margin-left: 20px; color: #666;">
        <li><code>identify_context()</code> - Associates your stable user ID with the request context</li>
        <li><code>posthog_client.set()</code> - Sets person properties such as email on the person profile</li>
        <li><code>user_signed_up</code> event - Tracks the signup action without PII in event properties</li>
    </ul>

    <h3 style="margin-top: 20px;">Code Example</h3>
    <pre>
# After creating the user
posthog_client = current_app.extensions.get('posthog')
if posthog_client:
    user_id = str(user.id)
    with new_context(client=posthog_client):
        identify_context(user_id)
        posthog_client.set(
            distinct_id=user_id,
            properties={
                'email': user.email,
                'is_staff': user.is_staff,
                'date_joined': user.date_joined.isoformat(),
            },
        )
        posthog_client.capture('user_signed_up', properties={'signup_method': 'form'})</pre>
</div>
{% endblock %}

```

---

## requirements.txt

```txt
Flask>=3.1.0
Flask-Login>=0.6.3
Flask-SQLAlchemy>=3.1.0
python-dotenv>=1.0.0
posthog>=8,<9
Werkzeug>=3.0.0

```

---

## run.py

```py
"""Development server entry point."""

from app import create_app

app = create_app()

if __name__ == "__main__":
    app.run(port=5001)

```

---

