# Roles and Permissions

## Roles

| Role | How it is assigned | Can do |
|---|---|---|
| Attendee | default; chosen at sign-up; GitHub users | browse published events, register, see own registrations |
| Organiser | chosen at sign-up | everything an attendee can, plus manage own events and sessions, analytics, AI assistant |
| Staff / superuser | created with `createsuperuser` | Django Admin, including subscription management |

The role is stored in `UserProfile.role`. A user without a profile is treated as an attendee.

## How access is enforced

Access is checked in the view layer, in three steps:

1. **Authentication**: every non-public view uses `@login_required`, which redirects to `/EventNow/login/`.
2. **Role check**: organiser views call `is_organiser(request.user)`; other users are redirected to the dashboard with an error message.
3. **Ownership**: events and sessions are looked up with the current user in the query, for example

   ```python
   event = get_object_or_404(Event, id=event_id, organiser=request.user)
   session = get_object_or_404(Session, id=session_id, event=event)
   ```

   An organiser who requests another organiser's event, or a session of an event they do not own, gets a 404, not someone else's data.

Further rules:

- Delete views only act on `POST`, so a link or a crawler cannot delete data with a `GET`.
- Public event pages only return events whose status is `published`.
- The AI assistant only adds event context for events owned by the requesting organiser.
