# Architecture

EventNow is a single Django project (`EventNow`) with one app (`EventNowapp`), following Django's Model–Template–View pattern. Views are function-based and render server-side templates; the only client-side requests are the AI assistant's `fetch` call and the Chart.js chart on the analytics page.

## Project layout

```
EventNow/
├── manage.py
├── EventNow/                 # project package
│   ├── settings.py           # apps, allauth, database, OpenAI key from .env
│   └── urls.py               # mounts the app, admin and allauth under /EventNow/
└── EventNowapp/              # the application
    ├── models.py             # UserProfile, Subscription, Event, Session, Registration
    ├── views.py              # all page views, auth, CRUD, analytics, AI assistant
    ├── urls.py               # app routes
    ├── admin.py              # Django Admin configuration (subscription archive action)
    ├── migrations/
    └── templates/EventNowapp/
        ├── base.html
        ├── components/       # navbar (with mobile menu), footer
        └── pages/            # one template per page
```

## Request flow

```mermaid
flowchart LR
    B[Browser] --> N[Nginx]
    N --> G[Gunicorn]
    G --> D[Django URL router]
    D --> V[View function]
    V --> M[(SQLite via Django ORM)]
    V --> T[Template + Tailwind CSS]
    V -.AI assistant only.-> O[OpenAI API]
    D --> A[django-allauth] -.OAuth2.-> GH[GitHub]
```

## URL map

All routes are mounted under `/EventNow/`.

| Path | View | Access |
|---|---|---|
| `/` | `landing` | public |
| `login/`, `logout/`, `signup/` | `login_view`, `logout_view`, `signup_view` | public |
| `accounts/…` | django-allauth (GitHub OAuth) | public |
| `dashboard/` | `dashboard` | logged in |
| `events/` | `event_list` | organiser |
| `events/new/` | `event_create` | organiser |
| `events/<id>/edit/`, `events/<id>/delete/` | `event_edit`, `event_delete` | organiser who owns the event |
| `events/<id>/sessions/` | `session_list` | event owner |
| `events/<id>/sessions/new/` | `session_create` | event owner |
| `events/<id>/sessions/<sid>/edit/`, `…/delete/` | `session_edit`, `session_delete` | event owner |
| `events/<id>/schedule/` | `session_schedule` | event owner |
| `event/<id>/` | `event_public` | public (published events only) |
| `event/<id>/register/` | `register_event` | form is public; submitting needs a login |
| `analytics/` | `analytics` | organiser |
| `ai-assistant/` | `ai_assistant` | organiser |
| `admin/` | Django Admin | staff |

## Data model

Five models in `EventNowapp/models.py`, built on Django's `User`.

```mermaid
erDiagram
    User ||--|| UserProfile : has
    User ||--|| Subscription : has
    User ||--o{ Event : organises
    Event ||--o{ Session : contains
    User ||--o{ Registration : makes
    Event ||--o{ Registration : receives
    Registration }o--o{ Session : "selects"
```

| Model | Key fields | Notes |
|---|---|---|
| `UserProfile` | `user` (1:1), `role` | `organiser` or `attendee`; drives access control |
| `Subscription` | `user` (1:1), `plan`, `status`, `created_at` | plans Free / Pro / Enterprise; status `active` or `archived` (archived instead of deleted) |
| `Event` | `organiser`, `title`, `description`, `start_date`, `end_date`, `location`, `format`, `category`, `capacity`, `status`, `registration_open` | status `draft`, `published` or `archived` |
| `Session` | `event`, `title`, `speaker`, `track`, `room`, `date`, `start_time`, `end_time`, `capacity` | `registered_count()` and `is_full()` helpers |
| `Registration` | `attendee`, `event`, `sessions` (M2M), `ticket_type`, `status`, `dietary_requirements`, `organisation`, `registered_at` | `unique_together = (attendee, event)` |

Deleting a user or event cascades to its dependent records.
