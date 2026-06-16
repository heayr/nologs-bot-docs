# Схема базы данных

## Обзор

Проект использует **PostgreSQL 16** (с фолбэком на SQLite для разработки) через **SQLAlchemy 2.0** с асинхронным драйвером `asyncpg`. Все модели определены в `database/models.py`, CRUD-операции — в `database/crud.py`.

---

## Таблицы

### users

Основная таблица пользователей. Хранит Telegram-данные, VPN-учётные записи и данные авторизации на сайте.

| Поле | Тип | Констрейнты | Описание |
|------|-----|-------------|----------|
| `id` | INTEGER | PK, AUTOINCREMENT | Внутренний ID |
| `telegram_id` | BIGINT | UNIQUE, INDEX, NULLABLE | Telegram ID пользователя |
| `username` | VARCHAR(128) | NULLABLE | Telegram @username |
| `first_name` | VARCHAR(256) | NOT NULL | Имя пользователя |
| `created_at` | TIMESTAMP | DEFAULT now() | Дата регистрации |
| `is_banned` | BOOLEAN | DEFAULT false | Забанен ли пользователь |
| `marzban_username` | VARCHAR(128) | NULLABLE | Имя в Marzban (формат `tg_{telegram_id}`) |
| `hysteria_client_id` | VARCHAR(128) | NULLABLE | ID клиента Hysteria 2 |
| `hysteria_password` | VARCHAR(256) | NULLABLE | Пароль аутентификации Hysteria |
| `site_login` | VARCHAR(64) | UNIQUE, INDEX, NULLABLE | Логин для сайта |
| `site_password_hash` | VARCHAR(256) | NULLABLE | bcrypt-хэш пароля сайта |
| `site_registered_at` | TIMESTAMP | NULLABLE | Дата регистрации на сайте |
| `referrer_id` | INTEGER | FK → users.id, NULLABLE | ID пригласившего пользователя |

**Индексы:**
- `ix_users_telegram_id` (UNIQUE) — поиск по Telegram ID
- `ix_users_site_login` (UNIQUE) — поиск по логину сайта

**Связи:**
- `referrer` — self-referencing FK (User → User)
- `referrals` — обратная связь (пользователи, приглашённые данным)
- `subscriptions` — список подписок пользователя
- `transactions` — список транзакций пользователя

---

### subscriptions

Подписки пользователей. Каждая покупка создаёт новую запись.

| Поле | Тип | Констрейнты | Описание |
|------|-----|-------------|----------|
| `id` | INTEGER | PK, AUTOINCREMENT | ID подписки |
| `user_id` | INTEGER | FK → users.id, NOT NULL | Владелец подписки |
| `plan_days` | INTEGER | NOT NULL | Длительность тарифа (0 = тестовый) |
| `started_at` | TIMESTAMP | NOT NULL | Дата начала |
| `expires_at` | TIMESTAMP | NOT NULL | Дата окончания |
| `is_active` | BOOLEAN | DEFAULT true | Активна ли подписка |
| `is_trial` | BOOLEAN | DEFAULT false | Тестовый ли доступ |
| `reminded_3d` | BOOLEAN | DEFAULT false | Напоминание за 3 дня отправлено |
| `reminded_1d` | BOOLEAN | DEFAULT false | Напоминание за 1 день отправлено |
| `transaction_id` | INTEGER | FK → transactions.id, NULLABLE | Связанная транзакция |

**Связи:**
- `user` → users (Back_populates)
- `transaction` → transactions

---

### transactions

Финансовые транзакции (покупки). Каждая попытка оплаты создаёт запись со статусом `pending`.

| Поле | Тип | Констрейнты | Описание |
|------|-----|-------------|----------|
| `id` | INTEGER | PK, AUTOINCREMENT | ID транзакции |
| `user_id` | INTEGER | FK → users.id, NOT NULL | Владелец |
| `amount` | FLOAT | NOT NULL | Сумма в рублях |
| `plan_days` | INTEGER | NOT NULL | Длительность тарифа |
| `payment_id` | VARCHAR(256) | NULLABLE | ID платежа в ЮKassa |
| `idempotence_key` | VARCHAR(256) | UNIQUE, NOT NULL | Ключ идемпотентности (UUID) |
| `status` | VARCHAR(32) | DEFAULT 'pending' | Статус: pending / completed / failed |
| `promo_code_id` | INTEGER | FK → promo_codes.id, NULLABLE | Использованный промокод |
| `created_at` | TIMESTAMP | DEFAULT now() | Дата создания |
| `completed_at` | TIMESTAMP | NULLABLE | Дата завершения |

**Возможные статусы:**
- `pending` — ожидает оплаты
- `completed` — оплата прошла, подписка активирована
- `failed` — платёж отменён или не найден

**Связи:**
- `user` → users (Back_populates)
- `promo_code` → promo_codes

---

### promo_codes

Промокоды. Создаются администратором или автоматически (приветственный промокод).

| Поле | Тип | Констрейнты | Описание |
|------|-----|-------------|----------|
| `id` | INTEGER | PK, AUTOINCREMENT | ID промокода |
| `code` | VARCHAR(64) | UNIQUE, NOT NULL | Код промокода (верхний регистр) |
| `discount_percent` | INTEGER | DEFAULT 0 | Скидка в процентах (0-100) |
| `free_days` | INTEGER | DEFAULT 0 | Бонусные дни к подписке |
| `plan_days` | INTEGER | NULLABLE | Привязка к тарифу (NULL = любой) |
| `max_uses` | INTEGER | DEFAULT 1 | Максимальное количество использований |
| `used_count` | INTEGER | DEFAULT 0 | Сколько раз использован |
| `expires_at` | TIMESTAMP | NULLABLE | Дата истечения |
| `is_active` | BOOLEAN | DEFAULT true | Активен ли промокод |
| `created_by_admin_id` | BIGINT | NOT NULL | Telegram ID создавшего админа (0 = автоматический) |

---

### admin_logs

Журнал действий администраторов.

| Поле | Тип | Констрейнты | Описание |
|------|-----|-------------|----------|
| `id` | INTEGER | PK, AUTOINCREMENT | ID записи |
| `admin_telegram_id` | BIGINT | NOT NULL | Telegram ID админа |
| `action` | VARCHAR(256) | NOT NULL | Тип действия |
| `target_user_id` | INTEGER | NULLABLE | ID целевого пользователя |
| `details` | TEXT | NULLABLE | Дополнительные детали |
| `created_at` | TIMESTAMP | DEFAULT now() | Дата действия |

**Типы действий:**
- `grant_key` — выдача подписки
- `ban` — бан пользователя
- `unban` — разбан пользователя

---

## ER-диаграмма (Mermaid)

```mermaid
erDiagram
    users {
        int id PK
        bigint telegram_id UK
        varchar username
        varchar first_name
        timestamp created_at
        boolean is_banned
        varchar marzban_username
        varchar hysteria_client_id
        varchar hysteria_password
        varchar site_login UK
        varchar site_password_hash
        timestamp site_registered_at
        int referrer_id FK
    }

    subscriptions {
        int id PK
        int user_id FK
        int plan_days
        timestamp started_at
        timestamp expires_at
        boolean is_active
        boolean is_trial
        boolean reminded_3d
        boolean reminded_1d
        int transaction_id FK
    }

    transactions {
        int id PK
        int user_id FK
        float amount
        int plan_days
        varchar payment_id
        varchar idempotence_key UK
        varchar status
        int promo_code_id FK
        timestamp created_at
        timestamp completed_at
    }

    promo_codes {
        int id PK
        varchar code UK
        int discount_percent
        int free_days
        int plan_days
        int max_uses
        int used_count
        timestamp expires_at
        boolean is_active
        bigint created_by_admin_id
    }

    admin_logs {
        int id PK
        bigint admin_telegram_id
        varchar action
        int target_user_id
        text details
        timestamp created_at
    }

    users ||--o{ subscriptions : "has"
    users ||--o{ transactions : "has"
    users ||--o{ users : "refers"
    transactions ||--o{ subscriptions : "linked by"
    promo_codes ||--o{ transactions : "applied to"
```

---

## Индексы

| Таблица | Индекс | Тип | Описание |
|---------|--------|-----|----------|
| `users` | `ix_users_telegram_id` | UNIQUE | Быстрый поиск пользователя по Telegram ID |
| `users` | `ix_users_site_login` | UNIQUE | Быстрый поиск пользователя по логину сайта |

> **Примечание:** PostgreSQL автоматически создаёт индексы для PRIMARY KEY и UNIQUE约束. Дополнительных индексов в коде не определено. При росте данных рекомендуется добавить индексы на:
> - `subscriptions.user_id` + `subscriptions.is_active` (частые запросы активных подписок)
> - `transactions.user_id` + `transactions.status` (поиск pending транзакций)
> - `transactions.payment_id` (поиск webhook'ом)

---

## Миграции

Миграции выполняются автоматически при старте приложения (`database/engine.py::init_db`).

### PostgreSQL миграции

Добавляют новые колонки, если их нет:

1. `users.site_login` (VARCHAR(64)) + уникальный индекс
2. `users.site_password_hash` (VARCHAR(256))
3. `users.site_registered_at` (TIMESTAMP)
4. `users.referrer_id` (INTEGER FK → users.id)
5. `users.telegram_id` — ALTER: DROP NOT NULL (для site-only пользователей)
6. `promo_codes.plan_days` (INTEGER)

> ⚠️ Миграции не удаляют колонки и не изменяют типы. При необходимости структурных изменений — используйте Alembic или ручные SQL-запросы.

---

## Основные запросы

### Регистрация/обновление пользователя

```sql
-- upsert: если пользователь есть — обновить, иначе создать
INSERT INTO users (telegram_id, username, first_name, created_at)
VALUES (123456789, 'john', 'John', NOW())
ON CONFLICT (telegram_id) DO UPDATE
SET username = EXCLUDED.username, first_name = EXCLUDED.first_name;
```

### Активная подписка пользователя

```sql
SELECT * FROM subscriptions
WHERE user_id = ? AND is_active = true
ORDER BY expires_at DESC
LIMIT 1;
```

### Все активные подписки (для планировщика)

```sql
SELECT * FROM subscriptions WHERE is_active = true;
```

### Пользователи с истекающими подписками (3 дня)

```sql
SELECT s.*, u.telegram_id, u.username, u.marzban_username
FROM subscriptions s
JOIN users u ON s.user_id = u.id
WHERE s.is_active = true
  AND s.expires_at <= NOW() + INTERVAL '3 days'
  AND s.expires_at > NOW()
  AND s.reminded_3d = false
  AND u.is_banned = false
  AND u.telegram_id IS NOT NULL;
```

### Pending транзакции старше N часов

```sql
SELECT * FROM transactions
WHERE status = 'pending'
  AND created_at < NOW() - INTERVAL '2 hours';
```

### Статистика

```sql
-- Всего пользователей
SELECT COUNT(*) FROM users;

-- Активные подписки
SELECT COUNT(*) FROM subscriptions WHERE is_active = true;

-- Выручка за сегодня
SELECT COALESCE(SUM(amount), 0)
FROM transactions
WHERE status = 'completed'
  AND completed_at >= DATE_TRUNC('day', NOW());

-- Выручка за месяц
SELECT COALESCE(SUM(amount), 0)
FROM transactions
WHERE status = 'completed'
  AND completed_at >= DATE_TRUNC('month', NOW());
```

### Деактивация подписки

```sql
UPDATE subscriptions SET is_active = false WHERE id = ?;
```

### Проверка других активных подписок

```sql
SELECT id FROM subscriptions
WHERE user_id = ?
  AND is_active = true
  AND id != ?
  AND expires_at > NOW()
LIMIT 1;
```

### Проверка использованного теста

```sql
SELECT id FROM transactions
WHERE user_id = ?
  AND plan_days = 0
  AND status = 'completed'
LIMIT 1;
```

### Поиск промокода

```sql
SELECT * FROM promo_codes
WHERE code = UPPER(?)
  AND is_active = true
  AND (expires_at IS NULL OR expires_at > NOW())
  AND used_count < max_uses;
```

### Реферальная статистика

```sql
SELECT COUNT(*) FROM users WHERE referrer_id = ?;