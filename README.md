# fastapi_ecommerce

Backend для e-commerce на FastAPI: аутентификация по JWT, базовые сущности магазина и API для работы с ними.

## Возможности
- Регистрация и логин пользователей.
- Выдача JWT access token (Bearer).
- Роли пользователей (например, user/admin) и защита эндпоинтов.
- Миграции БД через Alembic.

> Примечание: точный набор роутов смотри в Swagger UI после запуска.

## Стек
- Python 3.10+
- FastAPI
- Uvicorn
- SQLAlchemy
- Alembic
- PyJWT

## Структура
- `app/main.py` — точка входа (FastAPI app)
- `app/routers/` — роутеры (users/products/categories)
- `app/models/` — SQLAlchemy модели
- `app/schemas.py` — Pydantic схемы
- `app/auth.py` — JWT / auth utils
- `app/database.py` — подключение к БД
- `app/migrations/` — Alembic миграции



