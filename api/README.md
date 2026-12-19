# api
FastAPI service over PostgreSQL.

Planned files:
- `models.py`: SQLAlchemy tables: papers, tasks, datasets, metrics, results (with provenance), runs
- `main.py`: endpoints: `/tasks`, `/tasks/{id}/datasets`, `/leaderboard?task=&dataset=&metric=`, `/papers/{arxiv_id}`, `/sota-history`
- `migrations/`: Alembic
- `tests/`: endpoint tests on a seeded database
