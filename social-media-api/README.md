# Social Media API (FastAPI)

A REST backend for a social media app, built with **FastAPI**, **PostgreSQL**, **SQLAlchemy** and **Alembic**, with JWT authentication, automated tests and Docker support.

> Built by reimplementing the [freeCodeCamp FastAPI course](https://github.com/Sanjeev-Thiyagarajan/fastapi-course) by Sanjeev Thiyagarajan, as part of my AI Engineering learning roadmap.

## Features
- **Users**: register, fetch user by id (passwords hashed with bcrypt)
- **Auth**: login with OAuth2 password flow, returns a JWT access token
- **Posts**: full CRUD, owner-only update/delete, pagination + search, vote counts via SQL join
- **Votes**: like / unlike posts (one vote per user per post)
- **Migrations** with Alembic, **tests** with pytest against a separate test database

## Project structure
```
app/
  main.py        # FastAPI app, CORS, router registration
  models.py      # SQLAlchemy ORM models (User, Post, Vote)
  schemas.py     # Pydantic request/response schemas
  database.py    # DB engine + session dependency
  oauth2.py      # JWT creation and verification
  routers/       # auth, user, post, vote endpoints
alembic/         # database migrations
tests/           # pytest suite (users, posts, votes)
```

## Run locally
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env          # fill in your Postgres credentials
alembic upgrade head
uvicorn app.main:app --reload
```
Open interactive docs at http://127.0.0.1:8000/docs

## Run with Docker
```bash
cp .env.example .env
docker compose -f docker-compose-dev.yml up --build
```

## Tests
```bash
pytest -v
```

## API overview
| Method | Endpoint | Description |
|---|---|---|
| POST | `/users/` | Create user |
| GET | `/users/{id}` | Get user |
| POST | `/login` | Get JWT token |
| GET | `/posts/` | List posts (`limit`, `skip`, `search`) |
| POST | `/posts/` | Create post (auth) |
| GET/PUT/DELETE | `/posts/{id}` | Read / update / delete post |
| POST | `/vote/` | Add or remove a vote (auth) |
