# NoLogs VPN Bot

Telegram-бот для продажи VPN-подписок с интеграцией **Marzban** (VLESS/Xray) и **Hysteria 2** (QUIC). Бот предоставляет пользователям покупку подписок, тестовый доступ, управление ключами и инструкции по подключению на разных платформах. Оплата через ЮKassa с автоматической активацией через webhook.

Проект спроектирован для работы на одном сервере с помощью Docker Compose: PostgreSQL хранит данные пользователей и транзакций, Telegram-бот (aiogram) обеспечивает интерфейс взаимодействия, а Marzban и Hysteria 2 серверы управляют VPN-подключениями. Встроенный FastAPI-сервер обрабатывает webhook'и от ЮKassa и предоставляет REST API для будущего фронтенда.

> ⚠️ Этот репозиторий содержит **только документацию**. Исходный код бота находится в закрытом репозитории.

## Архитектура

```mermaid
graph TB
    subgraph "Пользователи"
        TG[Telegram клиент]
        WEB[Браузер / Фронтенд]
        VPN[Kлиент VPN]
    end

    subgraph "Сервер (Docker Compose)"
        BOT[Telegram Bot<br/>aiogram + FastAPI<br/>:8443]
        PG[(PostgreSQL 16<br/>:5432)]
        MARZBAN[Marzban Panel<br/>:8000]
        HYSTERIA[Hysteria 2<br/>:443]
    end

    subgraph "Внешние сервисы"
        TF[Telegram Bot API]
        YK[YooKassa]
    end

    TG -->|API| TF
    TF -->|webhook polling| BOT
    WEB -->|REST API| BOT
    BOT -->|SQL| PG
    BOT -->|REST API| MARZBAN
    BOT -->|REST API| HYSTERIA
    YK -->|webhook /webhook/yookassa| BOT
    VPN -->|VLESS/Xray| MARZBAN
    VPN -->|QUIC/Hysteria2| HYSTERIA
```

## Prerequisites

- Linux-сервер (тестировалось на Debian/Ubuntu)
- Docker и Docker Compose v2+
- Доменное имя с DNS A-записью на сервер (для HTTPS: подписки, Hysteria, webhook)
- Сертификаты TLS (Let's Encrypt через Certbot) для Hysteria 2
- Telegram Bot Token (от [@BotFather](https://t.me/BotFather))
- Аккаунт ЮKassa с Shop ID и Secret Key
- Установленный и настроенный Marzban (панель управления VPN)

## Быстрый старт

```bash
# 1. Клонировать репозиторий
git clone https://github.com/your-username/nologs-bot-docs.git
cd telegram_bot_nologs

# 2. Создать и заполнить .env файл
cp .env.example .env   # или создать вручную
nano .env              # заполнить все переменные

# 3. Запустить PostgreSQL и бота
docker compose up -d --build

# 4. Проверить логи
docker compose logs -f bot
```

> ⚠️ Hysteria 2 запускается отдельно из `hysteria/docker-compose.yml`. См. [docs/deployment.md](docs/deployment.md) для полной инструкции.

## Структура проекта

```
telegram_bot_nologs/
├── main.py                  # Точка входа: инициализация бота, планировщика, webhook-сервера
├── config.py                # Конфигурация из переменных окружения
├── docker-compose.yml       # PostgreSQL + Telegram Bot
├── Dockerfile               # Контейнер бота (Python 3.11)
├── requirements.txt         # Python-зависимости
│
├── database/
│   ├── models.py            # SQLAlchemy модели (User, Subscription, Transaction, PromoCode, AdminLog)
│   ├── crud.py              # Операции с БД (CRUD)
│   └── engine.py            # Движок SQLAlchemy + миграции
│
├── handlers/
│   ├── start.py             # /start, /help, /link — приветствие, навигация, привязка Telegram↔сайт
│   ├── subscription.py      # Покупка подписки, тестовый доступ, оплата
│   ├── key.py               # Получение VPN-ключей (VLESS, Hysteria2, QR)
│   ├── promo.py             # Ввод промокодов
│   ├── info.py              # Инструкции по подключению (iOS/Android/Windows/macOS)
│   ├── admin.py             # Админ-панель (/admin)
│   └── payments_callback.py # Проверка статуса оплаты
│
├── keyboards/
│   ├── main_menu.py         # Reply-клавиатура главного меню
│   ├── subscription.py      # Inline-клавиатуры тарифов и оплаты
│   └── admin.py             # Inline-клавиатура админ-панели
│
├── marzban/
│   ├── client.py            # Async-клиент Marzban REST API
│   └── schemas.py           # Pydantic-схемы ответов Marzban
│
├── hysteria/
│   ├── __init__.py          # Инициализация Hysteria-клиента
│   ├── client.py            # Async-клиент Hysteria 2 REST API
│   ├── config.yaml          # Конфигурация сервера Hysteria 2
│   └── docker-compose.yml   # Docker Compose для Hysteria 2
│
├── payments/
│   └── yookassa.py          # Интеграция с ЮKassa (создание платежей, webhook)
│
├── webhook/
│   └── server.py            # FastAPI-сервер: webhook ЮKassa + REST API для фронтенда + привязка Telegram↔сайт
│
├── scheduler/
│   ├── notifications.py     # Напоминания об окончании подписки
│   ├── payment_checker.py   # Проверка зависших платежей
│   └── cleanup.py           # Очистка истёкших подписок
│
├── utils/
│   ├── formatters.py        # Форматирование цен и дат
│   └── qr_generator.py     # Генерация QR-кодов
│
└── docs/
    ├── bot.md               # Документация Telegram-бота
    ├── api.md               # REST API документация
    ├── database.md          # Схема базы данных
    ├── deployment.md        # Инструкция по деплою
    └── architecture.md      # Архитектура и потоки данных
```

## Краткое описание сервисов

| Сервис | Описание | Порт |
|--------|----------|------|
| **PostgreSQL 16** | Хранение пользователей, подписок, транзакций, промокодов | `127.0.0.1:5432` |
| **Telegram Bot** | Основной процесс: aiogram polling + FastAPI webhook-сервер | `:8443` (webhook/API) |
| **Marzban** | VPN-панель управления (внешняя, не часть compose) | `:8000` (API), `:8443` (подписки) |
| **Hysteria 2** | QUIC-based VPN сервер | `:443` (QUIC), `127.0.0.1:25590` (API) |
| **YooKassa** | Внешний сервис обработки платежей | — |

## Документация

| Документ | Описание |
|----------|----------|
| [docs/ARCHITECTURE.md](./ARCHITECTURE.md) | **Основная документация** — архитектура, деплой, API, FAQ |
| [docs/api.md](./api.md) | REST API документация |
| [docs/database.md](./database.md) | Схема базы данных |
| [docs/deployment.md](./deployment.md) | Пошаговая инструкция по деплою |
| [docs/bot.md](./bot.md) | Документация Telegram-бота |
| [docs/security_checklist.md](./security_checklist.md) | Чеклист безопасности |
| [docs/architecture.md](./architecture.md) | Архитектура и потоки данных |
| [docs/HYSTERIA2_README.md](./HYSTERIA2_README.md) | Интеграция Hysteria 2 |

## Лицензия

**Proprietary.** Все права защищены. Использование материалов документации — только с разрешения автора.