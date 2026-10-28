# Getting Started

Run EventNow locally with Django's development server.

## Requirements

- Python 3.12 or newer (developed with Python 3.14)
- Packages (the versions used for the deployment):
  - `Django==6.0.3`
  - `django-allauth[socialaccount]==65.16.1`
  - `openai`
  - `python-dotenv`

## Setup

```bash
git clone https://github.com/zhifengStephen/EventNow.git
cd EventNow/EventNow

python -m venv venv
# Windows: venv\Scripts\activate    macOS/Linux: source venv/bin/activate
pip install "Django==6.0.3" "django-allauth[socialaccount]==65.16.1" openai python-dotenv

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open <http://127.0.0.1:8000/EventNow/>. All routes, including the admin at `/EventNow/admin/`, are under the `/EventNow/` prefix.

## Environment variables

Create a `.env` file next to `manage.py`:

```
OPENAI_API_KEY=your-key-here
```

Without a key, everything works except the AI assistant, which returns an error message.

## GitHub login (optional)

1. Create an OAuth app on GitHub (Settings → Developer settings → OAuth Apps) with the callback URL
   `http://127.0.0.1:8000/EventNow/accounts/github/login/callback/`.
2. In Django Admin, add a **Social application**: provider GitHub, with the app's client ID and secret, and add your site to it.
3. "Continue with GitHub" on the login and sign-up pages then works.

## First steps

1. Sign up as an **Organiser**, create an event and add sessions on tracks A–C.
2. Publish the event, then open its public page.
3. Sign up as an **Attendee** in another browser and register for the event and some sessions.
4. Back as the organiser, check the dashboard, the schedule and the analytics page.
