# AI Assistant

Organisers get an in-app assistant at `/EventNow/ai-assistant/` that helps with planning, suggests improvements and answers questions about their events.

## How it works

1. The page lists the organiser's events in a selector and shows a chat box.
2. On send, JavaScript `fetch` posts JSON `{"message": …, "event_id": …}` to the same URL, with the CSRF token in the `X-CSRFToken` header.
3. The view checks that the user is an organiser. If an event is selected, it loads it **only if the organiser owns it** and builds a plain-text context: title, description, dates, location, format, total registrations, capacity, and each session's title, speaker, track, room and time.
4. It calls the OpenAI Chat Completions API:
   - model `gpt-5.4-mini`
   - a system prompt that defines the assistant's role ("concise, practical and professional") and includes the event context
   - the user's message
   - `max_completion_tokens=500`
5. The reply is returned as JSON and shown in the chat; errors are returned as JSON with status 500.

The page carries the notice "Practice responsible AI use".

## Configuration

The API key is read from the environment (`OPENAI_API_KEY`), loaded from a `.env` file with `python-dotenv`. `.env` is listed in `.gitignore`, so the key is never committed.

## Design notes and limitations

- **Grounded on the organiser's own data**: the model sees only the selected event, so answers about that event are based on its stored details rather than guesses.
- **Single-turn**: each request sends only the current message; earlier messages in the chat are not sent back to the model.
- **Session registration counts**: the context line for each session is meant to show `registered/capacity`, but `registered_count` is interpolated without being called, so the model receives the method's text representation instead of the number. Calling `s.registered_count()` fixes it.
- **No rate limit**: every request uses the deployment's OpenAI credit; a public deployment should limit requests per user.
