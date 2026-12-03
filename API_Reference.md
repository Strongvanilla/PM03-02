# API Reference — ComputerStore API

**Базовый URL:** `https://localhost:7172/api`
**Аутентификация:** JWT Bearer. Токен получается через `POST /auth/login` и передается в заголовке:
`Authorization: Bearer <token>`

## 1. Авторизация
### POST /auth/login
Аутентификация пользователя по данным таблицы `Пользователи` (Логин, Хеш_пароля, Роль).

**Request Body:**
```json
{ "login": "admin", "password": "admin123" }
