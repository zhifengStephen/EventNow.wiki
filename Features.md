# Features

All pages live under the `/EventNow/` URL prefix. See [[Architecture]] for the full URL map.

## Public pages (no login needed)

### Landing page (`/EventNow/`)
- Shows the three most recently created **published** events.
- Shows the total number of sessions across those events and whether registration is currently open for any published event.
- Links to sign up, log in and each event's public page.

### Public event page (`/EventNow/event/<id>/`)
- Only published events are reachable; drafts return 404.
- Lists the event details and its sessions grouped by track (A, B, C).

## Accounts

- **Sign up** with username, email, password and a role (Organiser or Attendee). A user profile and a Free subscription are created automatically.
- **Log in** with username and password, or with **GitHub** ("Continue with GitHub", via django-allauth).
- Logging in redirects to the dashboard; logging out returns to the landing page.

## Attendee

### Register for an event (`/EventNow/event/<id>/register/`)
- Choose a ticket type (Standard, Student, VIP), select sessions, and optionally enter an organisation and dietary requirements.
- Registering requires a login. One registration per attendee per event (enforced by a database constraint and checked in the view).
- Sessions that are already full are skipped when the registration is saved.

### Dashboard
- Lists the attendee's registrations and the events they belong to.

## Organiser

### Dashboard
- Totals for the organiser's events, registrations and sessions, plus the five most recent events.

### Events (`/EventNow/events/`)
- List of the organiser's own events, 10 per page.
- Create and edit: title, description, start and end date, location, format (in-person, online, hybrid), category (conference, meetup, workshop, networking), capacity and whether registration is open.
- Save as **draft** or **publish**. Only published events appear on public pages.
- Delete (POST only).

### Sessions (`/EventNow/events/<id>/sessions/`)
- Add, edit and delete sessions: title, speaker, track (A, B, C), room, date, start and end time, capacity.
- Sessions are listed by date and start time and grouped by track; each shows registered count against capacity.

### Schedule (`/EventNow/events/<id>/schedule/`)
- Timetable grid: one table per day, one row per time slot, one column per track.

### Analytics (`/EventNow/analytics/`)
- Registrations and sessions per event, with totals and a Chart.js bar chart.

### AI Assistant (`/EventNow/ai-assistant/`)
- Ask questions about event planning; optionally pick one of your events so the assistant can see its details and sessions. See [[AI Assistant]].

## Administrator (Django Admin, `/EventNow/admin/`)

- Manage users' profiles, events, sessions and registrations.
- **Subscriptions**: list with plan, status and creation date; filter by status and plan; search by username; 10 per page.
- Bulk action **Archive selected subscriptions** sets their status to `archived` instead of deleting them, so subscription history is kept.
