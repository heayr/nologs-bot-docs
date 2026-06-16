# Архитектура и потоки данных

## Обзор

Проект представляет собой **монолитный Telegram-бот** с встроенным FastAPI-сервером, который управляет VPN-подписками через внешние панели (Marzban для VLESS/Xray и Hysteria 2 для QUIC). Все компоненты запускаются на одном сервере через Docker Compose.

---

## Как сервисы общаются между собой

```mermaid
graph TB
    subgraph "Клиенты"
        TG[Telegram]
        WEB[Фронтенд]
        VPN[VPN-клиент]
        YK_EXT[YooKassa]
    end

    subgraph "Основной сервер"
        BOT["🤖 Telegram Bot<br/>(aiogram + FastAPI)<br/>Порт: WEBHOOK_PORT (8443)"]
        PG[("🐘 PostgreSQL 16<br/>Порт: 5432")]
    end

    subgraph "VPN-серверы"
        MARZ["📡 Marzban<br/>Порт: 8000 (API)<br/>Порт: 8443 (подписки)"]
        HYST["⚡ Hysteria 2<br/>Порт: 443 (QUIC)<br/>Порт: 25590 (API)"]
    end

    TG <-->|"Long Polling"| BOT
    WEB <-->|"REST API (JWT)"| BOT
    BOT <-->|"SQL (asyncpg)"| PG
    BOT <-->|"HTTP REST API"| MARZ
    BOT <-->|"HTTP REST API"| HYST
    YK_EXT -->|"Webhook POST"| BOT
    VPN -->|"VLESS/Xray"| MARZ
    VPN -->|"QUIC/Hysteria2"| HYST
```

### Протоколы взаимодействия

| От | Куда | Протокол | Описание |
|----|------|----------|----------|
| Telegram Bot API | Бот | HTTPS (Long Polling) | Получение обновлений от Telegram |
| Бот | PostgreSQL | TCP (asyncpg) | SQL-запросы через SQLAlchemy |
| Бот | Marzban | HTTP REST (localhost:8000) | Управление VPN-пользователями |
| Бот | Hysteria 2 | HTTP REST (localhost:25590) | Управление клиентами (API) |
| YooKassa | Бот | HTTPS POST (webhook) | Уведомления об оплате |
| VPN-клиент | Marzban | VLESS/Xray (порт 443) | VPN-трафик клиента |
| VPN-клиент | Hysteria 2 | QUIC (порт 443) | VPN-трафик клиента |
| Фронтенд | Бот | HTTP REST API | JWT-авторизация, управление подпиской |

> **Примечание:** Hysteria 2 API на `127.0.0.1:25590` используется только для документации и будущего расширения. В текущей реализации клиенты Hysteria аутентифицируются общим паролем (`HYSTERIA_AUTH_PASSWORD`), а не через индивидуальные учётные записи в API.

---

## Потоки данных

### 1. Регистрация пользователя (Telegram)

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant TG as Telegram API
    participant BOT as Бот
    participant DB as PostgreSQL
    participant MARZ as Marzban

    U->>TG: /start
    TG->>BOT: Update(message)
    BOT->>DB: create_or_update_user()
    DB-->>BOT: User object
    BOT->>DB: get_active_subscription()
    DB-->>BOT: Subscription or None
    
    alt Новый пользователь
        BOT->>DB: create_promo_code("WELCOME{id}")
        DB-->>BOT: PromoCode
        BOT->>TG: Приветствие + промокод
    else Существующий с подпиской
        BOT->>TG: Приветствие + статус подписки
    end
```

### 2. Покупка подписки

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant BOT as Бот
    participant DB as PostgreSQL
    participant MARZ as Marzban
    participant YK as YooKassa

    U->>BOT: 🛒 Купить подписку
    BOT->>U: Список тарифов
    
    U->>BOT: Выбор тарива (plan:30)
    BOT->>U: Цена + кнопка оплаты
    
    U->>BOT: 💳 Перейти к оплате (pay:30)
    BOT->>YK: create_payment()
    YK-->>BOT: payment_id + confirmation_url
    BOT->>DB: create_transaction(status=pending)
    BOT->>U: Ссылка на оплату

    Note over U,YK: Пользователь оплачивает

    alt Webhook (автоматически)
        YK->>BOT: POST /webhook/yookassa (payment.succeeded)
        BOT->>DB: get_transaction_by_payment_id()
        BOT->>DB: get_user_by_id()
    else Ручная проверка
        U->>BOT: ✅ Я оплатил
        BOT->>YK: check_payment_status()
        YK-->>BOT: succeeded
    end

    BOT->>BOT: _activate_subscription()
    BOT->>MARZ: create_user() или update_user()
    MARZ-->>BOT: OK
    BOT->>DB: create_subscription()
    BOT->>DB: complete_transaction()
    BOT->>U: ✅ Ключи (VLESS + Hysteria2)
```

### 3. Получение VPN-ключей

```mermaid
sequenceDiagram
    participant U as Пользователь
    participant BOT as Бот
    participant DB as PostgreSQL
    participant MARZ as Marzban

    U->>BOT: 🔑 Мой ключ
    BOT->>DB: get_user_by_telegram_id()
    DB-->>BOT: User (marzban_username)
    BOT->>DB: get_active_subscription()
    DB-->>BOT: Subscription
    
    alt Подписка активна
        BOT->>MARZ: get_user(marzban_username)
        MARZ-->>BOT: {links: ["vless://..."]}
        BOT->>BOT: Генерация Hysteria2 ссылки
        BOT->>U: VLESS + Hysteria2 ссылки + QR
    else Нет подписки
        BOT->>U: Предложение купить подписку
    end
```

### 4. Напоминания и деактивация (Scheduler)

```mermaid
sequenceDiagram
    participant SCHED as Планировщик<br/>(APScheduler)
    participant BOT as Бот
    participant DB as PostgreSQL
    participant MARZ as Marzban
    participant U as Пользователь

    loop Каждые 60 минут
        SCHED->>BOT: check_subscriptions()
        BOT->>DB: get_all_active_subscriptions()
        DB-->>BOT: [Subscription]
        
        loop Для каждой подписки
            alt До окончания 3 дня
                BOT->>U: ⏰ Подписка истекает через 3 дн.
            else До окончания 1 день
                BOT->>U: 🚨 Подписка истекает завтра!
            else Истекла
                BOT->>DB: deactivate_subscription()
                BOT->>DB: has_other_active_subscription()
                alt Нет других активных
                    BOT->>MARZ: update_user(expire = now - 1)
                    BOT->>U: ❌ Подписка истекла
                end
            end
        end
    end
```

### 5. Проверка зависших платежей

```mermaid
sequenceDiagram
    participant SCHED as Планировщик<br/>(каждые 2 мин)
    participant BOT as Бот
    participant DB as PostgreSQL
    participant YK as YooKassa
    participant MARZ as Marzban
    participant U as Пользователь

    SCHED->>BOT: check_pending_payments()
    BOT->>DB: get_pending_transactions_older_than(2h)
    DB-->>BOT: [Transaction]
    
    loop Для каждой транзакции
        BOT->>YK: check_payment_status(payment_id)
        
        alt succeeded
            BOT->>DB: get_user_by_id()
            BOT->>BOT: _activate_subscription()
            BOT->>MARZ: create/update user
            BOT->>DB: create_subscription() + complete_transaction()
            BOT->>U: ✅ Ключи активированы
        else canceled
            BOT->>DB: fail_transaction()
        end
    end
```

---

## Где что хранится и почему

### Данные в PostgreSQL

| Что | Таблица | Почему здесь |
|-----|---------|--------------|
| Пользователи (Telegram ID, логин, VPN-имена) | `users` | Централизованный каталог, связь с Telegram и VPN |
| Подписки (сроки, активность) | `subscriptions` | История покупок, контроль доступа, планировщик |
| Транзакции (суммы, статусы, платежи) | `transactions` | Финансовая отчётность, reconciliation с ЮKassa |
| Промокоды | `promo_codes` | Маркетинг, контроль использования |
| Логи админов | `admin_logs` | Аудит действий |

### Данные в Marzban (внешняя панель)

| Что | Зачем |
|-----|-------|
| VPN-пользователи (username, expire, data_limit, links) | Управление подключениями VLESS/Xray |
| Inbound конфигурация | Протоколы и порты для подключения |
| Статистика трафика | Мониторинг использования |

> Marzban — источник истины для VPN-подключений. Бот синхронизирует только имя пользователя (`tg_{telegram_id}`) и срок действия.

### Данные в Hysteria 2

| Что | Зачем |
|-----|-------|
| Клиенты (shared password) | Аутентификация VPN-клиентов |
| Конфигурация сервера (QUIC, masquerade) | Параметры сервера |

> Hysteria 2 использует **общий пароль** для всех клиентов, а не индивидуальные учётные записи. Каждый клиент генерирует свою ссылку `hysteria2://password@host:port?...`.

### Данные в ЮKassa

| Что | Зачем |
|-----|-------|
| Платежи (payment_id, status, amount) | Обработка оплаты |
| Webhook'и (события платежей) | Уведомление бота об успешной оплате |

### Файловые данные

| Путь | Что | Почему |
|------|-----|--------|
| `./data/` | Данные приложения | Монтируется из volume |
| `./logs/bot.log` | Логи бота (ротация 10MB × 7 файлов) | Диагностика проблем |
| `hysteria/certs/` | TLS-сертификаты для Hysteria | QUIC требует TLS |

---

## Архитектурные решения

### Почему host networking?

Контейнеры бота и Hysteria 2 используют `network_mode: host`:

- **Бот**: должен обращаться к PostgreSQL и Marzban по `127.0.0.1` без port mapping
- **Hysteria**: QUIC-протокол (UDP) poorly supported через Docker bridge NAT; прямой доступ к порту 443 критичен
- **Trade-off**: потеря изоляции контейнеров в обмен на простоту и производительность

### Почему монолитный бот + FastAPI?

Бот и API-сервер работают в одном процессе:

- Упрощает деплой (1 контейнер вместо 2)
- Бот имеет прямой доступ к БД и клиентам Marzban/Hysteria
- Webhook-сервер на том же порту, что и бот
- **Trade-off**: restart бота (обновление кода) приводит к кратковременной недоступности API

### Идемпотентность платежей

Активация подписки защищена от race condition:

1. Webhook от ЮKassa может прийти одновременно с нажатием кнопки «✅ Я оплатил»
2. `_activate_subscription` проверяет статус транзакции перед активацией
3. Если транзакция уже `completed` — пропускает повторную активацию

### Мультипротокольная поддержка

Пользователь получает доступ к обоим VPN-протоколам одновременно:

- **VLESS/Xray** (через Marzban) — основной протокол, поддержка подписок
- **Hysteria 2** (QUIC) — альтернатива, лучше работает на мобильных сетях (LTE/5G)

Оба протокола аутентифицируются по-разному:
- VLESS: индивидуальный UUID в ссылке (уникальный для каждого пользователя)
- Hysteria 2: общий пароль (`HYSTERIA_AUTH_PASSWORD`) для всех пользователей

---

## Планировщик задач (APScheduler)

| Задача | Интервал | Описание |
|--------|----------|----------|
| `check_subscriptions` | 60 минут | Напоминания (3 дня, 1 день), деактивация истёкших |
| `check_pending_payments` | 2 минуты | Проверка зависших pending транзакций |
| `cleanup_expired` | 6 часов | Уборка пропущенных истёкших подписок |

---

## Потоки входящих запросов

### Telegram Long Polling

```
Telegram API → aiogram polling → Dispatcher → Middleware (Ban → RateLimit) → Router → Handler → Response
```

### YooKassa Webhook

```
YooKassa → HTTPS POST → nginx/reverse proxy → FastAPI (/webhook/yookassa)
→ Verify IP → Parse JSON → DB lookup → _activate_subscription → Send keys to Telegram
```

### REST API (Фронтенд)

```
Браузер → HTTPS → nginx → FastAPI (/api/*)
→ JWT Authorization → DB query → JSON Response
```

---

## Миграции и обновление схемы

При старте приложения (`init_db()`):

1. `Base.metadata.create_all()` — создаёт таблицы, которых нет
2. `_migrate_db()` — проверяет наличие колонок через `information_schema` и добавляет недостающие

Это **не** полноценная система миграций. Каждая миграция:
- Проверяет существует ли колонка
- Добавляет её через `ALTER TABLE` если нет
- Создаёт индекс если нужно
- Игнорирует ошибки (не падает)

> Для продакшена рекомендуется переход на **Alembic** для управления миграциями.