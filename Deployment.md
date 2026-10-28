# Deployment

EventNow was deployed to a **UQCloud zone** (a University of Queensland Linux VM) for the course. That deployment is no longer online. This page records how it was set up.

## Stack

```
Browser ──> Nginx ──> Gunicorn ──> Django (EventNow) ──> SQLite
```

- **Nginx** receives requests for `/EventNow/` and forwards them to Gunicorn.
- **Gunicorn** (25.3) runs the Django WSGI application `EventNow.wsgi`.
- **SQLite** stores the data in `db.sqlite3` next to `manage.py`. The file is excluded from Git.

## Settings for the zone

In `EventNow/settings.py`:

```python
ALLOWED_HOSTS = ["infs3202-1bb0725a.uqcloud.net", "127.0.0.1", "localhost"]
CSRF_TRUSTED_ORIGINS = ["https://infs3202-1bb0725a.uqcloud.net"]
ACCOUNT_DEFAULT_HTTP_PROTOCOL = "https"   # allauth builds HTTPS OAuth callback URLs
```

Because the app is served under `/EventNow/`, every route, the admin and allauth are mounted under that prefix in `EventNow/urls.py`, and `LOGIN_URL` / `LOGIN_REDIRECT_URL` use it too.

## Steps

1. Copy the project to the zone and create a virtual environment; install the packages listed in [[Getting Started]] plus `gunicorn`.
2. Put `OPENAI_API_KEY` in `.env` on the server.
3. `python manage.py migrate` and `python manage.py createsuperuser`.
4. Start Gunicorn bound to a local port or socket.
5. Add an Nginx location for `/EventNow/` that proxies to Gunicorn and passes the `Host` and `X-Forwarded-Proto` headers.
6. Make sure the process user can write both `db.sqlite3` **and its directory**: SQLite creates a journal file next to the database, so a read-only directory causes "attempt to write a readonly database".
7. Update the GitHub OAuth app's callback URL to `https://<host>/EventNow/accounts/github/login/callback/`.

## Before deploying again

See [[Security#known-limitations]]: set `DEBUG = False`, move `SECRET_KEY` to the environment and serve static files with `collectstatic`.
