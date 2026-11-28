# Lms

Subscription-based Learning Management System MVP for individual learners.

## Scope

Lms provides learner accounts, a course catalog, subscription-gated video/text lessons, progress tracking, basic quizzes, learner dashboards, administrator content management, recurring monthly/annual billing, transactional notifications, and GDPR-oriented privacy workflows.

## References

- [Approved PRD](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS676/pages/622593)
- [Architecture Plan](https://akshaykumarbmaifx.atlassian.net/wiki/spaces/LMS676/pages/164039)
- Immutable implementation reference: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)

## Development

```bash
pip install -r requirements.txt
uvicorn app.main:app --reload
pytest
```

The repository is a backend foundation. The approved architecture defines the modular monolith boundaries and the future responsive web client, managed services, security, data model, and delivery approach.
