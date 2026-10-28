# EventNow

EventNow is a cloud-based event management SaaS platform for conferences, meetups, workshops and networking events. Organisers create events, build multi-track session schedules and track registrations; attendees browse published events and register for the sessions they want to attend.

It was built as an individual project for INFS3202/7202 Web Information Systems at the University of Queensland (March – May 2026) and was deployed to a UQCloud zone with Nginx and Gunicorn. The UQCloud deployment is no longer online; see [[Getting Started]] to run it locally.

## At a glance

| | |
|---|---|
| Backend | Django 6.0 (MTV), Python |
| Database | SQLite |
| Front end | Django templates, Tailwind CSS, Chart.js, vanilla JavaScript (`fetch`) |
| Authentication | Django auth (username + password) and GitHub OAuth2 via django-allauth |
| AI | OpenAI API (`gpt-5.4-mini`) for an in-app organiser assistant |
| Deployment | UQCloud zone, Nginx reverse proxy + Gunicorn |

## Main features

- Two roles, **Organiser** and **Attendee**, with role-based access control on every organiser page
- Event CRUD with draft / published states and pagination
- Session CRUD on three tracks, with a timetable view by date, time slot and track
- Public event pages with a registration form (ticket type, session selection, dietary requirements)
- Session capacity tracking: full sessions cannot be added to a registration
- Organiser dashboard and analytics chart of registrations and sessions per event
- AI assistant that answers questions using the selected event's details and sessions
- Django Admin for SaaS subscription management, with a bulk archive action instead of deletion
- Responsive layout with a mobile hamburger menu

## Wiki pages

- [[Features]]: what each role can do, page by page
- [[Architecture]]: project layout, URL map and data model
- [[Roles and Permissions]]: how access is enforced
- [[AI Assistant]]: how the OpenAI integration works
- [[Security]]: protections in place and known limitations
- [[Getting Started]]: run EventNow locally
- [[Deployment]]: how it was deployed to UQCloud
