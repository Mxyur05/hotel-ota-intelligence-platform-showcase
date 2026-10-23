# hotel_backend/

Documentation placeholder for the Django project configuration layer (source code excluded).

## Responsibilities

- Central Django settings, middleware, and root URL routing.
- Database configuration using PostgreSQL via DATABASE_URL in production (via dj-database-url), with automatic SQLite fallback for local development.
- Static asset serving configured for Gunicorn and WhiteNoise deployments.
- Environment-driven configuration for secrets and optional SMTP alert recipients.