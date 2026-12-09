# Лабораторная работа 8

Выполнил Игорь Гергет

## Запуск

В папке проекта лежит локальный `.env`. В свежем клоне создай его из `.env.example` и заполни значения

```powershell
docker compose up --build -d
docker compose ps
```

- Swagger UI - `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON - `http://localhost:8080/v3/api-docs`
- pgAdmin - `http://localhost:5050`, для подключения к БД внутри pgAdmin используй хост `postgres` и порт `5432`

В Swagger нажми **Authorize** и вставь JWT из `POST /auth/login`

`JWT_SECRET` должен содержать минимум 32 байта. `ADMIN_EMAIL` и `ADMIN_PASSWORD` можно оставить пустыми, если администратор не нужен

## GitHub Actions

CI запускает тесты и проверяет Compose на PR. CD отправляет образ в GHCR после push в основную ветку
