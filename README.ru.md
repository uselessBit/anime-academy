<div align="center">

# Anime Academy

[English](./README.md) · **Русский**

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

Веб-приложение для просмотра и каталогизации аниме с бэкендом на FastAPI (PostgreSQL, Redis, SQLAdmin, Alembic) и фронтендом на React 19 + Vite.

## Реализованный функционал

### Бэкенд (`backend/`)
- **Авторизация и пользователи:** на базе `fastapi-users` (JWT/cookie, поддержка OAuth, профили пользователей).
- **Каталог и серии:** аниме, жанры (many-to-many), серии (`anime_series`), статусы просмотра (`user_anime_status`), рейтинги и комментарии с ответами.
- **Кэширование:** middleware на базе Redis.
- **Админ-панель:** SQLAdmin для управления моделями базы данных.
- **Миграции:** Alembic, применяются автоматически через `entrypoint.sh`.

### Фронтенд (`frontend/`)
- SPA на React 19, Vite, React Router 7, Axios и SCSS.

## Структура проекта

```text
anime-academy/
├── backend/
│   ├── migrations/         # Миграции Alembic
│   ├── src/
│   │   ├── admin/          # Модели SQLAdmin
│   │   ├── clients/        # Клиенты PostgreSQL (SQLAlchemy) и Redis
│   │   ├── server/         # FastAPI, роутеры (v1), middleware
│   │   ├── services/       # Бизнес-логика
│   │   ├── settings/       # Конфигурация (Pydantic Settings)
│   │   └── container.py    # DI-контейнер
│   ├── .env-example
│   ├── Dockerfile
│   └── pyproject.toml
├── frontend/               # Клиент на React 19 + Vite
└── docker-compose.yml
```

---

## Локальный запуск

### 1. Настройте переменные окружения

```bash
cp backend/.env-example backend/.env
```

Заполните в `backend/.env` данные для PostgreSQL, `USER_SECRET_KEY` и параметры Redis.

### 2. Запустите бэкенд, PostgreSQL, Redis и Adminer

```bash
docker compose up --build
```

- **Backend API и Swagger:** `http://localhost:8000/docs`
- **Adminer (веб-интерфейс БД):** `http://localhost:8080`

### 3. Запустите фронтенд

```bash
cd frontend
npm install
npm run dev
```
