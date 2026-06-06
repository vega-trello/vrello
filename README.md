# Vrello

Trello-like task tracking app

## Requirements

- Docker

## Environment Variables

All variables live in `.env` at the project root (next to `docker-compose.yml`). Copy the example to get started:

```bash
cp .env.example .env
```

| Variable                 | Default                   | Description                                               |
| ------------------------ | ------------------------- | --------------------------------------------------------- |
| `POSTGRES_USER`          | `postgres`                | PostgreSQL username                                       |
| `POSTGRES_PASSWORD`      | `changeme`                | PostgreSQL password — **change in production**            |
| `POSTGRES_DB`            | `vrello`                  | PostgreSQL database name                                  |
| `JWT_SECRET`             | `change-me-in-production` | Secret used to sign JWT tokens — **change in production** |
| `BASE_PATH`              | `/`                       | URL subpath the app is served under                       |
| `FRONTEND_PORT`          | `5173`                    | Host port nginx is exposed on                             |
| `INTERNAL_FRONTEND_PORT` | `80`                      | Port nginx listens on inside the container                |
| `BACKEND_PORT`           | `8080`                    | Host port the backend API is exposed on                   |
| `INTERNAL_BACKEND_PORT`  | `8080`                    | Port the backend listens on inside the container          |

> **Note:** `BASE_PATH` is baked into the frontend bundle at build time by Vite. Always pass `--build` when changing it, otherwise the old path is still in the served files.

---

## Running

```bash
# Start everything
docker compose up --build -d
```

The app will be available at `http://localhost:${FRONTEND_PORT}${BASE_PATH}`.

With defaults: `http://localhost:5173/`

# Authors

- @pachadare [v.andrey-cher@yandex.ru] [github](https://github.com/pachandre)
- @mcqueen95 [kirill2000firsov@mail.ru] [github](https://github.com/mcqueeN995)
