# FastAPI Backend

A **FastAPI** backend with **PostgreSQL**, **SQLAlchemy 2.0 (async)**, and **Alembic** migrations.

## Features

- Modular project layout (`api`, `core`, `models`, `schemas`, `crud`, `services`)
- Async PostgreSQL via SQLAlchemy + `asyncpg`
- Alembic database migrations
- Pydantic v2 schemas and settings
- Health check endpoint
- Pytest + httpx test setup

## Project Structure

```
FastAPI-backend/
├── alembic/                 # Database migrations
│   ├── versions/
│   └── env.py
├── app/
│   ├── api/                 # Route handlers
│   │   ├── deps.py          # Shared dependencies
│   │   └── v1/
│   │       ├── endpoints/
│   │       └── router.py
│   ├── core/                # Config, database engine
│   ├── crud/                # Database operations
│   ├── models/              # SQLAlchemy ORM models
│   ├── schemas/             # Pydantic schemas
│   ├── services/            # Business logic layer
│   └── main.py              # FastAPI app factory
├── tests/
├── .env.example
├── requirements.txt
└── run.py
```

## Quick Start

### 1. Clone and set up environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# macOS / Linux
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
```

### 2. Set up PostgreSQL

Install and run PostgreSQL locally, then create the database (default name: `fastapi_db`). Update `DATABASE_URL` and `DATABASE_URL_SYNC` in `.env` if your credentials or host differ.

### 3. Run migrations

```bash
alembic upgrade head
```

### 4. Start the API server

```bash
python run.py
```

Or with uvicorn directly:

```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### 5. Open API docs

- Swagger UI: [http://localhost:8000/docs](http://localhost:8000/docs)
- ReDoc: [http://localhost:8000/redoc](http://localhost:8000/redoc)

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/health` | Health check |

## Database Migrations

Create a new migration after model changes:

```bash
alembic revision --autogenerate -m "describe your change"
alembic upgrade head
```

Rollback one revision:

```bash
alembic downgrade -1
```

## Environment Variables

Copy `.env.example` to `.env` and adjust as needed:

| Variable | Description |
|----------|-------------|
| `DATABASE_URL` | Async SQLAlchemy URL (`postgresql+asyncpg://...`) |
| `DATABASE_URL_SYNC` | Sync URL for Alembic (`postgresql://...`) |
| `DEBUG` | Enable debug mode and SQL echo |
| `CORS_ORIGINS` | Comma-separated allowed origins |

## Running Tests

```bash
pytest
```

## Adding a New Module

1. **Model** — add `app/models/your_model.py` and export in `app/models/__init__.py`
2. **Schema** — add Pydantic schemas in `app/schemas/`
3. **CRUD** — add database ops in `app/crud/`
4. **Endpoint** — add router in `app/api/v1/endpoints/` and register in `app/api/v1/router.py`
5. **Migration** — run `alembic revision --autogenerate -m "add your_model"`

## License

MIT
