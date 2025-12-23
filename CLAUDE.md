# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Contact Manager API - a REST API for managing contacts built with FastAPI and MySQL, containerized with Docker.

## Commands

```bash
# Start application (wait ~30s for MySQL init)
docker compose up -d

# Stop application (preserves data)
docker compose down

# Stop and remove all data
docker compose down -v

# View logs
docker compose logs -f api
```

## Architecture

```
app/
├── main.py              # FastAPI app entry point, includes router from api.py
├── api.py               # API routes using FastAPI APIRouter
├── data_interactor.py   # DB_Interactor class - static methods for MySQL connection
├── entities/
│   └── contact.py       # Contact entity class with to_dict() method
└── data_access/
    └── contact_da.py    # ContactDA class - static CRUD methods for contacts
```

**Data flow:** `api.py` → `ContactDA` (data_access) → `DB_Interactor` (connection) → MySQL

## Key Design Decisions

- No ORM - uses raw SQL queries with parameterized statements
- Static methods throughout (`DB_Interactor`, `ContactDA`)
- Pydantic models for request/response validation in `api.py`
- Environment variables for DB config (loaded from `.env` by Docker Compose)

## API Endpoints

- `GET /contacts` - List all contacts
- `POST /contacts` - Create contact (returns `{message, id}`)
- `PUT /contacts/{id}` - Update contact
- `DELETE /contacts/{id}` - Delete contact

## Database

- MySQL 8.0 with schema in `sql/init.sql`
- Table: `contacts` (id, first_name, last_name, phone_number)
- phone_number has UNIQUE constraint
