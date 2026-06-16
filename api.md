# Документация API

Документация описывает все внешние API, с которыми взаимодействует проект: **Marzban REST API**, **Hysteria 2 REST API**, **ЮKassa API**, а также встроенный **FastAPI-сервер** (webhook + REST для фронтенда).

---

## 1. Marzban REST API

Бот взаимодействует с Marzban через HTTP API. Клиент реализован в `marzban/client.py`.

### Аутентификация

```
POST /api/admin/token
Content-Type: application/x-www-form-urlencoded

username=<your_username>&password=<your_password>
```

**Ответ:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIs..."
}
```

Токен передаётся в заголовке `Authorization: Bearer {token}` для всех последующих запросов. При получении 401 бот автоматически перезапрашивает токен.

### Эндпоинты

#### Создание пользователя

```
POST /api/user
Authorization: Bearer {token}
Content-Type: application/json

{
  "username": "tg_123456789",
  "expire": 1735689600,
  "data_limit": 0,
  "proxies": {
    "vless": {}
  },
  "inbounds": {
    "vless": ["VLESS"]
  }
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `username` | string | Уникальное имя пользователя |
| `expire` | int | Unix timestamp истечения подписки |
| `data_limit` | int | Лимит трафика в байтах (0 = безлимит) |
| `proxies` | object | Протоколы для пользователя |
| `inbounds` | object | Inbound теги по протоколам |

**Ответ:** `201 Created` — объект пользователя

**Особенность:** при получении 409 (пользователь уже существует) — удаляет и создаёт заново.

#### Получение пользователя

```
GET /api/user/{username}
Authorization: Bearer {token}
```

**Ответ:**
```json
{
  "username": "tg_123456789",
  "proxies": {"vless": {...}},
  "expire": 1735689600,
  "data_limit": 0,
  "data_usage": 1024000,
  "status": "active",
  "links": [
    "vless://uuid@host:443?..."
  ],
  "subscription_url": "https://your-domain.com/sub/tg_123456789"
}
```

#### Обновление пользователя

```
PUT /api/user/{username}
Authorization: Bearer {token}
Content-Type: application/json

{
  "expire": 1735689600,
  "data_limit": 0
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `expire` | int | Новый timestamp истечения |
| `data_limit` | int | Новый лимит трафика (опционально) |

#### Удаление пользователя

```
DELETE /api/user/{username}
Authorization: Bearer {token}
```

**Ответ:** `200 OK` (игнорируется при ошибке)

#### Список пользователей

```
GET /api/users?offset=0&limit=100
Authorization: Bearer {token}
```

#### Статистика системы

```
GET /api/system
Authorization: Bearer {token}
```

**Ответ:**
```json
{
  "version": "0.x.x",
  "mem_total": 4294967296,
  "mem_used": 1073741824,
  "cpu_usage": 15.3,
  "total_user": 50,
  "users_active": 30,
  "incoming_bandwidth": 1073741824,
  "outgoing_bandwidth": 536870912,
  "incoming_bandwidth_speed": 0,
  "outgoing_bandwidth_speed": 0,
  "uptime": "3d 4h"
}
```

#### Inbounds

```
GET /api/inbounds
Authorization: Bearer {token}
```

**Ответ:** список inbound'ов (в разных форматах в зависимости от версии Marzban).

### Коды ошибок Marzban

| Код | Описание | Действие бота |
|-----|----------|---------------|
| `200` | Успех | — |
| `201` | Пользователь создан | — |
| `401` | Неавторизован | Перезапрос токена |
| `409` | Пользователь уже существует | Удаление + повторное создание |
| `422` | Невалидные данные | Логирование ошибки |
| `500` | Серверная ошибка | Логирование ошибки |

---

## 2. Hysteria 2 REST API

Клиент реализован в `hysteria/client.py`. API слушает на `127.0.0.1:25590`.

### Аутентификация

```
POST /login
Content-Type: application/json

{
  "password": "<your_api_password>"
}
```

### Эндпоинты

| Метод | Путь | Описание |
|-------|------|----------|
| `POST` | `/login` | Аутентификация администратора |
| `GET` | `/api/clients` | Список всех клиентов |
| `POST` | `/api/clients` | Добавление клиента |
| `PUT` | `/api/clients/{id}` | Обновление клиента |
| `DELETE` | `/api/clients/{id}` | Удаление клиента |
| `GET` | `/api/traffic` | Статистика трафика |

#### Добавление клиента

```
POST /api/clients
Content-Type: application/json

{
  "name": "hysteria_tg_123456789",
  "password": "auth_password_hex"
}
```

> **Примечание:** В текущей реализации бот **не создаёт** клиентов через Hysteria API, а только генерирует клиентские ссылки на основе общего пароля аутентификации (`HYSTERIA_AUTH_PASSWORD`). Клиенты Hysteria аутентифицируются одним shared-паролем, а не индивидуальными учётными данными.

---

## 3. ЮKassa API

Интеграция через Python-библиотеку `yookassa==3.10.1`.

### Аутентификация

```python
Configuration.account_id = "<your_shop_id>"
Configuration.secret_key = "<your_secret_key>"
```

### Создание платежа

```python
YKPayment.create({
    "amount": {"value": "299.00", "currency": "RUB"},
    "confirmation": {
        "type": "redirect",
        "return_url": "https://your-url.com"
    },
    "capture": True,
    "test": True,
    "description": "VPN подписка на 30 дней",
    "metadata": {
        "telegram_user_id": "123456789",
        "plan_days": "30"
    }
}, idempotence_key)
```

**Ответ:**
```python
{
    "id": "2a17f8d6-...",
    "confirmation_url": "https://yookassa.ru/checkout/...",
    "idempotence_key": "uuid"
}
```

### Проверка статуса платежа

```python
YKPayment.find_one(payment_id)
# payment.status: "pending" | "waiting_for_capture" | "succeeded" | "canceled"
```

### Webhook'и

Регистрируются автоматически при старте бота для событий:
- `payment.succeeded`
- `payment.canceled`
- `payment.waiting_for_capture`

Верификация IP webhook'а происходит по белому списку диапазонов IP ЮKassa:
```
185.71.76.0/27
185.71.77.0/27
77.75.153.0/25
77.75.156.11
77.75.156.35
77.75.154.128/25
2a02:5180::/32
```

---

## 4. Встроенный FastAPI-сервер

Реализован в `webhook/server.py`. Запускается на порту `WEBHOOK_PORT` (по умолчанию `8443`) внутри контейнера бота.

### Аутентификация

Два типа авторизации:

1. **JWT Bearer Token** — для новых эндпоинтов (`/api/auth/*`, `/api/user/*`, `/api/payment/*`). Токен создаётся при регистрации/логине, срок жизни 72 часа.
2. **Legacy Bearer Token** — для `/api/v1/user/{id}/status`. Сравнивается с `WEB_API_TOKEN`.

Заголовок: `Authorization: Bearer {jwt_token}`

### Эндпоинты

#### Авторизация

##### Регистрация

```
POST /api/auth/register
Content-Type: application/json

{
  "login": "mylogin",
  "password": "mypassword123",
  "ref": "123"
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `login` | string | Логин (3-64 символа) |
| `password` | string | Пароль (минимум 6 символов) |
| `ref` | string? | Реферальный код (ID или логин пригласившего) |

**Ответ `200`:**
```json
{
  "token": "eyJhbGciOi...",
  "user_id": 1,
  "login": "mylogin"
}
```

**Ошибки:**
- `400` — невалидные параметры
- `409` — логин уже занят

##### Привязка Telegram к сайту

Два направления привязки:

**Направление 1: Код сгенерирован на сайте → вставлен в Telegram бота**

1. Получите код на сайте:

```
POST /api/auth/get-link-code
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "code": "A1B2C3D4",
  "expires_in_hours": 24
}
```

2. Вставьте код в Telegram бот командой `/link A1B2C3D4`.

**Направление 2: Код сгенерирован в Telegram боте → вставлен на сайте**

1. Получите код командой `/link` в Telegram боте.
2. Вставьте код на сайте:

```
POST /api/auth/link-telegram
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "code": "A1B2C3D4"
}
```

**Ответ `200`:**
```json
{
  "token": "eyJhbGciOi...",
  "user_id": 1,
  "login": "mylogin",
  "telegram_id": 123456789
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `code` | string | Одноразовый код привязки (обязательно) |
| `telegram_id` | int? | Telegram ID (опционально, если код содержит ID) |

**Ошибки:**
- `400` — невалидный/просроченный код, Telegram уже привязан
- `409` — Telegram привязан к другому аккаунту

##### Логин

```
POST /api/auth/login
Content-Type: application/json

{
  "login": "mylogin",
  "password": "mypassword123"
}
```

**Ответ `200`:** аналогичен регистрации.

**Ошибки:**
- `401` — неверные учётные данные

##### Текущий пользователь

```
GET /api/auth/me
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "id": 1,
  "login": "mylogin",
  "telegram_id": 123456789,
  "first_name": "WebUser",
  "created_at": "2025-01-15T12:00:00",
  "has_active_subscription": true,
  "subscription_expires": "2025-02-15T12:00:00"
}
```

#### Цены

```
GET /api/prices
```

**Ответ `200`:**
```json
{
  "plans": [
    {"days": 1, "price": 49},
    {"days": 30, "price": 299},
    {"days": 60, "price": 549},
    {"days": 90, "price": 749},
    {"days": 180, "price": 1299},
    {"days": 365, "price": 2199}
  ],
  "currency": "RUB"
}
```

#### Создание платежа

```
POST /api/payment/create
Authorization: Bearer {jwt_token}
Content-Type: application/json

{
  "plan_days": 30,
  "promo_code": "WELCOME123"
}
```

| Параметр | Тип | Описание |
|----------|-----|----------|
| `plan_days` | int | Количество дней тарифа (1, 30, 60, 90, 180, 365) |
| `promo_code` | string? | Промокод (опционально) |

**Ответ `200`:**
```json
{
  "payment_id": "2a17f8d6-...",
  "confirmation_url": "https://yookassa.ru/checkout/...",
  "amount": 299.0,
  "plan_days": 30
}
```

**Ошибки:**
- `400` — невалидный план / промокод / сумма <= 0
- `500` — ошибка создания платежа

#### Статус подписки

```
GET /api/user/status
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "active": true,
  "expires_at": "2025-02-15T12:00:00",
  "plan_days": 30,
  "is_trial": false,
  "started_at": "2025-01-15T12:00:00"
}
```

#### VPN-ключи

```
GET /api/user/keys
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "marzban": {
    "username": "tg_123456789",
    "subscription_url": "https://your-domain.com/sub/tg_123456789"
  },
  "hysteria": {
    "hysteria_link": "hysteria2://password@host:443?sni=...",
    "server": "your-domain.com",
    "port": 443
  }
}
```

#### История транзакций

```
GET /api/user/transactions
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "transactions": [
    {
      "id": 1,
      "amount": 299.0,
      "plan_days": 30,
      "status": "completed",
      "created_at": "2025-01-15T12:00:00",
      "completed_at": "2025-01-15T12:01:00"
    }
  ]
}
```

#### Реферальная информация

```
GET /api/user/referral
Authorization: Bearer {jwt_token}
```

**Ответ `200`:**
```json
{
  "referral_code": "1",
  "referral_count": 5,
  "referral_url": "https://your-domain.com/?ref=1"
}
```

#### Webhook ЮKassa

```
POST /webhook/yookassa
Content-Type: application/json
X-Real-IP: 185.71.76.1

{
  "event": "payment.succeeded",
  "object": {
    "id": "2a17f8d6-..."
  }
}
```

Верификация IP-адреса отправителя. При `payment.succeeded` — автоматическая активация подписки. При `payment.canceled` — пометка транзакции как failed + уведомление пользователя.

#### Health Check

```
GET /health
```

**Ответ `200`:**
```json
{
  "status": "ok",
  "bot": "running",
  "db": "connected"
}
```

#### Legacy: статус пользователя

```
GET /api/v1/user/{telegram_id}/status
Authorization: Bearer {WEB_API_TOKEN}
```

**Ответ `200`:**
```json
{
  "active": true,
  "expires_at": "2025-02-15T12:00:00",
  "plan_days": 30
}
```

### Коды ошибок FastAPI

| Код | Описание |
|-----|----------|
| `200` | Успех |
| `400` | Невалидные параметры запроса |
| `401` | Неавторизован / невалидный JWT |
| `403` | Webhook от неизвестного IP |
| `404` | Пользователь не найден |
| `409` | Конфликт (логин занят, webhook уже зарегистрирован) |
| `500` | Серверная ошибка |