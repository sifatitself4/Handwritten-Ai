# HandWrite AI

Turn typed text or a PDF's text into a handwritten-looking PDF. Flutter (Android + Web) + FastAPI.

**Status:** backend (Phases 1–3) done; Flutter app next.

## Run the backend

```bash
cd backend
python -m venv .venv && source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
uvicorn app.main:app --reload                        # http://localhost:8000/docs
pytest                                               # run tests
```

With Docker: `docker compose up --build` (from the repo root).

## Try it

```bash
curl -X POST localhost:8000/api/v1/generate -H 'Content-Type: application/json' \
  -d '{"text":"Hello from HandWrite AI!","style_id":"HW-006","paper":"ruled"}' -o out.pdf
```

See `docs/` for the API, architecture and font licenses.
