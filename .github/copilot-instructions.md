# Copilot Instructions

## Project overview

This is a small FastAPI web application for browsing and signing up for Mergington High School extracurricular activities.

- `src/app.py` defines the FastAPI application, in-memory data, and API routes.
- `src/static/` contains the browser UI (`index.html`, `app.js`, and `styles.css`).
- FastAPI mounts `src/static/` at `/static`; `/` redirects to `/static/index.html`.
- `requirements.txt` is the Python dependency manifest.
- `.devcontainer/devcontainer.json` provides Python 3.13 and installs `requirements.txt` on container creation.
- `.vscode/launch.json` is the VS Code debug configuration for the app.

There is no separate frontend build, package manifest, or database layer.

## Setup and running

Install dependencies from the repository root:

```bash
pip install -r requirements.txt
```

Run the app with hot reload:

```bash
uvicorn src.app:app --reload --reload-include "src/static/*"
```

The equivalent VS Code launch configuration is **Launch Mergington WebApp**. It listens on port `8000` by default.

- App: http://localhost:8000/
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

Although `src/README.md` suggests `python app.py`, `src/app.py` does not contain a `__main__` entry point; use the Uvicorn commands above.

## Tests and linting

No test files or lint configuration are currently present. `pytest.ini` sets the repository root on `pythonpath`, but pytest is not included in `requirements.txt`.

For a pytest suite added to the repository:

```bash
# Full suite
pytest

# One test module
pytest tests/test_app.py

# One test function
pytest tests/test_app.py::test_get_activities

# Match test names by substring
pytest -k "signup"
```

There is currently no configured build, linter, formatter, or JavaScript test runner.

## Architecture and data flow

`src/app.py` is the complete backend:

- `activities` is a module-level Python dictionary keyed by activity name.
- Each activity contains `description`, `schedule`, `max_participants`, and `participants`.
- State is process memory only and is lost whenever the server restarts.
- `GET /activities` returns the dictionary directly.
- `POST /activities/{activity_name}/signup` receives `email` as a query parameter and appends it to an activity's participants.
- Unknown activity names return FastAPI `HTTPException` status `404`.

The static browser code does not use a frontend framework or build step:

- On load, `src/static/app.js` calls `GET /activities`.
- It builds activity cards and populates the activity selector from the returned dictionary.
- Signup uses `POST /activities/{activity_name}/signup?email=...`, with both path segment and query parameter URL-encoded.
- API failures are rendered in the existing `message` element and also logged to the browser console.

## Repository conventions

- Keep the FastAPI app in `src/app.py` unless the application grows enough to justify separating routers/models.
- Keep browser assets in `src/static/`; the server mounts that directory as `/static`.
- Activity names are the current primary key for routes and lookups. Preserve URL encoding for names in frontend requests.
- Student identity is represented by email strings. The signup route currently accepts a query parameter rather than a JSON body.
- Preserve the in-memory `activities` behavior unless persistence is explicitly requested.
- When adding tests, use FastAPI's test client and reset or isolate the module-level activity state between tests, because `activities` is shared process state.
- Match the existing Python and browser naming styles: snake_case for Python, camelCase for JavaScript variables and functions, kebab-case for route/DOM-related static assets where already established.
