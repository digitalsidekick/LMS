# LMS

Minimal paid PDF learning portal MVP. Students can discover courses, pay online, read protected PDF lessons in-browser, and track completion. Administrators manage courses, lessons, pricing, and enrollment information.

## Documentation

- [Product Requirements Document](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS/pages/393410)
- [Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS/pages/393431)
- Immutable architecture reference: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

## Local start

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The repository contains the initial application skeleton. Implementation should follow `docs/ARCHITECTURE.md` and the approved PRD.
