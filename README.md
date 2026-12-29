# Commission Board

A marketplace where people who want custom art can find an artist by style, price and turnaround, request a piece, and track it until it's done.

![Browse page: 16 artists with filters for art style, commission type and price](docs/screenshots/browse.png)

![Artist profile: availability, rating, turnaround and commission sheet](docs/screenshots/artist.png)

The artists are made up and the photos are random placeholders from [Lorem Picsum](https://picsum.photos).

## What it does

**For clients**
- Filter artists by art style, commission type, content tags, price range, turnaround and whether they have open slots.
- Request a commission and follow its status.
- Review the artist once the piece is finished.

**For artists**
- Set up a profile with offerings, prices, portfolio images and terms.
- Accept, decline, start and complete requests from a dashboard.
- Review clients too, so both sides have a reputation.

## How it works

| Part | Built with |
|---|---|
| Frontend | React 18, React Router, Tailwind CSS, Vite |
| Backend | Python, FastAPI, Pydantic, SQLAlchemy |
| Database | SQLite, with Alembic migrations |
| Sign-in | JWT tokens, bcrypt password hashing |

This is a solo project. The parts I'd point to first:

**A commission can only move in valid steps.** The rules live in one place, [`commission_flow.py`](backend/app/services/commission_flow.py). It checks both the step and who is asking: only the artist can accept, start or complete a job, and once work has started, only the artist can cancel.

```mermaid
stateDiagram-v2
    [*] --> requested
    requested --> accepted
    requested --> declined
    accepted --> in_progress
    accepted --> cancelled
    in_progress --> completed
    in_progress --> cancelled
```

**Mature content is hidden by the server, not just the page.** Restricted artists and images are left out of the API response unless the signed-in account has confirmed its age and asked to see them. The rules are in [`artist_query.py`](backend/app/services/artist_query.py), with their own [tests](backend/tests/test_restricted_gate.py).

**User input isn't trusted.** HTML is stripped from text, logins are rate limited, and uploads are checked by their first bytes instead of their file name.

The API has 35 endpoints. With the backend running, you can try them at http://localhost:8000/api/docs.

## Run it

You need Node.js and Python 3. These commands are for Windows PowerShell.

**1. Backend**

```powershell
cd backend
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
.venv\Scripts\python.exe -m alembic upgrade head
.venv\Scripts\python.exe -m app.seed
.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

**2. Frontend**, in a second terminal at the project root

```powershell
npm install
npm run dev:web
```

Open http://localhost:5173.

On macOS or Linux, use `.venv/bin/python` instead of `.venv\Scripts\python.exe`, and `cp` instead of `Copy-Item`.

## Tests

```powershell
cd backend
.venv\Scripts\python.exe -m pip install pytest httpx
.venv\Scripts\python.exe -m pytest
```

There are 62 tests, covering sign-in, artist filtering, the commission steps, mature-content rules and reviews. They cover 85% of the backend, not counting the scripts that create sample data. The weakest spots are image uploads and editing an artist profile. The frontend has no automated tests yet.

## What doesn't work yet

- **Saving an artist doesn't stick.** The bookmark button only changes on screen. The API for it exists, but the button isn't connected to it.
- **Uploaded images don't show up.** The upload is saved, but the page looks for the file on the wrong port. The sample artists use web links, so they aren't affected.
- **The age check is on trust.** People confirm their own age; nothing verifies it.
- **No payments.** Prices are agreed in the app, but no money moves through it.
- **The sign-in token is kept in `localStorage`.** A secure cookie would be safer.
- **It isn't online.** It only runs on your own computer for now.
