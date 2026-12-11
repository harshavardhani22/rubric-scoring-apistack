# Rubric Scoring Studio

A full-stack assessment prototype. The existing FastAPI backend validates four rubric scores, calculates totals, returns consistent validation errors, and stores submissions in SQLite. A responsive HTML/CSS/JavaScript interface is served from the same FastAPI application.

## Technology
- Python 3.10+
- FastAPI and Pydantic
- SQLite (Python standard library)
- HTML, CSS and vanilla JavaScript frontend
- Pytest and HTTPX

## Rubric
The prototype uses four illustrative criteria, each scored from 0 to 25: `technical` (Technical Skills), `communication` (Communication), `problem_solving` (Problem Solving), and `presentation` (Presentation). Maximum total: 100. Change `app/scoring.py` only if the mentor provides a different rubric.

## Run locally (Windows)
```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```
If PowerShell blocks activation, use `venv\Scripts\activate.bat` in Command Prompt.

## Run locally (macOS/Linux)
```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Open the app at `http://127.0.0.1:8000/`. API docs: `http://127.0.0.1:8000/docs`. The UI fetches the rubric, submits scores, displays the result and criterion breakdown, and retrieves saved submissions by ID. It uses same-origin API requests; no separate frontend server or CORS setup is required.

## API endpoints
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/health` | Health check |
| GET | `/api/v1/rubric` | Rubric criteria and maximum score |
| POST | `/api/v1/submissions` | Validate, total, and save scores |
| GET | `/api/v1/submissions/{submission_id}` | Retrieve a saved submission |

## Example request
```json
{
  "student_name": "Harsha",
  "scores": {"technical": 25, "communication": 20, "problem_solving": 25, "presentation": 20}
}
```

## Validation behavior
- All four criteria are required; unknown criteria are rejected.
- Scores must be integers from 0 through 25 inclusive.
- Student name must contain non-whitespace text and be at most 100 characters.
- Extra request fields are rejected.
- Validation errors return HTTP 422 with `error.code`, `error.message`, and `error.details`.
- Unknown submission IDs return HTTP 404.
- Each successful POST creates a new database record.

## Tests
```bash
pytest -v
```

## Deploy to Render
1. Push this project to GitHub.
2. In Render, select **New + → Blueprint** and connect the repository.
3. Render reads `render.yaml`; review and create the web service.
4. Wait for deployment and open the public `https://...onrender.com/` URL.
5. Test `/`, `/health`, and `/docs` in a private/incognito browser window.

The blueprint mounts a persistent disk for SQLite. If using another host, configure persistent storage or an external database; ephemeral filesystems can lose SQLite data after restarts. A free instance may take a little time to wake up.

## PPT screenshots
Capture genuine screenshots from your running/deployed app: initial evaluation form, completed evaluation result, `/docs`, successful POST response, and a validation error for a score above 25.

## Security note
This prototype uses no external AI service and requires no API keys. Use sample/demo student data only. Do not commit credentials or real student data.
