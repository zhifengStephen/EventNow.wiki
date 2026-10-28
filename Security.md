# Security

## Protections in place

| Threat | Protection |
|---|---|
| SQL injection | All database access goes through the Django ORM, which uses parameterised queries; there is no raw SQL. |
| Cross-site request forgery | Every form includes `{% csrf_token %}`; the AI assistant's `fetch` call sends the token in the `X-CSRFToken` header. |
| Cross-site scripting | Django templates escape variables by default; user-entered text (event descriptions, session titles, dietary requirements) is rendered escaped. |
| Unauthorised access | `@login_required`, an organiser role check and owner-scoped queries in every organiser view; see [[Roles and Permissions]]. |
| Destructive `GET` requests | Delete views act only on `POST`. |
| Leaked API keys | The OpenAI key is read from `.env`, which is excluded by `.gitignore`. |
| Password storage | Django's default password hashing (PBKDF2) via `create_user`. |

## Known limitations

EventNow was built as a course project, and these points would need work before real production use:

- **Settings**: `SECRET_KEY` is hard-coded in `settings.py` and `DEBUG = True`. Both should come from the environment, with `DEBUG = False` in production.
- **Input validation**: views read `request.POST` directly instead of using Django Forms, so, for example, an end date before the start date is accepted, and malformed values cause a server error instead of a form message.
- **Self-assigned roles**: anyone can choose the Organiser role at sign-up. A real SaaS product would gate this behind an approval step or a paid plan.
- **Registration limits**: full sessions are skipped, but the event-level `capacity` and the `registration_open` flag are not checked when a registration is submitted, and the waitlist status is not used yet.
- **GitHub OAuth scope**: the provider requests the `user` and `repo` scopes; signing in only needs `read:user` (and `user:email`).
- **GitHub profile creation**: the profile-creation handler listens to allauth's `social_account_added` signal, which fires when a social account is connected to an existing user. New GitHub sign-ups rely on the fallback that users without a profile are treated as attendees; `user_signed_up` would be the more precise signal.
