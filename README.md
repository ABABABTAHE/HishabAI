# HishabAI

AI-assisted, offline-first bookkeeping for small shop owners (Bangla voice entry, OCR invoices, khata, inventory, cash flow).

| Directory | Purpose |
|-----------|---------|
| `frontend/flutter_app/` | Flutter mobile app (feature-first, clean architecture) |
| `backend/app/` | FastAPI server: APIs, business logic, persistence |
| `ai_services/` | Voice, transcription, transaction parsing, OCR, business intelligence |
| `database/` | PostgreSQL migrations, seeds, schema docs |
| `docs/` | SRS, architecture, API, UI, testing, deployment docs |
| `scripts/`, `infrastructure/` | Dev scripts and deployment config |

Start here: `docs/architecture/project_structure.md`.

## Run

```bash
# Backend
cd backend && python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt && uvicorn app.main:app --reload

# Frontend
cd frontend/flutter_app && flutter run
```
# HishabAI
