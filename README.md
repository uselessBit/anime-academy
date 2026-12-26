<div align="center">

# Anime Academy

**English** · [Русский](./README.ru.md)

<br />

[![FastAPI](https://img.shields.io/badge/FastAPI-18181B?style=for-the-badge&logo=fastapi&logoColor=009688)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL_15-18181B?style=for-the-badge&logo=postgresql&logoColor=4169E1)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis_7-18181B?style=for-the-badge&logo=redis&logoColor=DC382D)](https://redis.io/)
[![React](https://img.shields.io/badge/React_19-18181B?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-18181B?style=for-the-badge&logo=vite&logoColor=A855F7)](https://vitejs.dev/)
[![SCSS](https://img.shields.io/badge/SCSS-18181B?style=for-the-badge&logo=sass&logoColor=CC6699)](https://sass-lang.com/)
[![Docker](https://img.shields.io/badge/Docker-18181B?style=for-the-badge&logo=docker&logoColor=2496ED)](https://www.docker.com/)

</div>

---

An anime streaming and catalog web application with a FastAPI backend (PostgreSQL, Redis, SQLAdmin, Alembic) and a React 19 + Vite frontend.

## Implemented Features

### Backend (`backend/`)
- **Authentication & Users:** powered by `fastapi-users` (JWT/cookie auth, OAuth support, user profiles with descriptions).
- **Anime Catalog & Episodes:** anime titles, genres (many-to-many), episodes (`anime_series`), user watch statuses (`user_anime_status`), ratings, and nested comments.
- **Caching:** Redis caching middleware for faster responses.
- **Admin Panel:** SQLAdmin dashboard for managing all database models.
- **Migrations:** Alembic migrations applied automatically via `entrypoint.sh`.

### Frontend (`frontend/`)
- React 19 SPA built with Vite, React Router 7, Axios, and SCSS.

## Project Structure

```text
anime-academy/
├── backend/
│   ├── migrations/         # Alembic database migrations
│   ├── src/
│   │   ├── admin/          # SQLAdmin model views
│   │   ├── clients/        # PostgreSQL (SQLAlchemy) and Redis clients
│   │   ├── server/         # FastAPI app, routers (v1), middlewares
│   │   ├── services/       # Business logic
│   │   ├── settings/       # Pydantic settings
│   │   └── container.py    # Dependency injection container
│   ├── .env-example
│   ├── Dockerfile
│   └── pyproject.toml
├── frontend/               # React 19 + Vite client
└── docker-compose.yml
```

---

## Local Setup

### 1. Configure environment variables

```bash
cp backend/.env-example backend/.env
```

Edit `backend/.env` and set your PostgreSQL credentials, `USER_SECRET_KEY`, and Redis host/port.

### 2. Start Backend, PostgreSQL, Redis, and Adminer

```bash
docker compose up --build
```

- **Backend API & Swagger:** `http://localhost:8000/docs`
- **Adminer (DB UI):** `http://localhost:8080`

### 3. Start Frontend

```bash
cd frontend
npm install
npm run dev
```
