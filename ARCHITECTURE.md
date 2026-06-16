# NoLogs VPN Bot — Полная техническая документация

> **Версия документа:** 1.0  
> **Последнее обновление:** Июнь 2026  
> **Язык:** Русский

---

## Содержание

1. [Обзор архитектуры](#1-обзор-архитектуры)
2. [Структура проекта](#2-структура-проекта)
3. [Настройка окружения](#3-настройка-окружения)
4. [Инструкция по развертыванию (production)](#4-инструкция-по-развертыванию-production)
5. [Интеграция с Marzban](#5-интеграция-с-marzban)
6. [Интеграция с Hysteria2](#6-интеграция-с-hysteria2)
7. [Платёжная интеграция (ЮKassa)](#7-платёжная-интеграция-юkassa)
8. [Управление пользователями и подписками](#8-управление-пользователями-и-подписками)
9. [Административные функции](#9-административные-функции)
10. [Отладка и мониторинг](#10-отладка-и-мониторинг)
11. [Часто задаваемые вопросы (FAQ)](#11-часто-задаваемые-вопросы-faq)
12. [Заключение и рекомендации](#12-заключение-и-рекомендации)
13. [История изменений](#13-история-изменений)
14. [Известные проблемы](#14-известные-проблемы)

---

## 1. Обзор архитектуры

### 1.1. Общая схема взаимодействия

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          ПОЛЬЗОВАТЕЛИ                                    │
│                                                                          │
│  ┌─────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Telegram    │  │   Браузер    │  │  VPN-клиент  │  │  VPN-клиент  │  │
│  │  клиент      │  │  (сайт)     │  │  (VLESS)     │  │  (QUIC)      │  │
│  └──────┬───────┘  └──────┬──────┘  └──────┬───────┘  └──────┬───────┘  │
└─────────┼─────────────────┼────────────────┼─────────────────┼──────────┘
          │                 │                │                 │
          ▼                 ▼                │                 │
┌──────────────────────────────────────────────────────────────────────────┐
│                         СЕРВЕР (Docker Compose)                          │
│                                                                          │
│  ┌─────────────────────────────────┐  ┌──────────────────────────────┐  │
│  │       Telegram Bot              │  │       PostgreSQL 16           │  │
│  │  aiogram 3 + FastAPI           │  │                              │  │
│  │  (основной процесс)            │  │  • users                     │  │
│  │                                │  │  • subscriptions             │  │
│  │  • Handlers (UI логика)        │◄►│  • transactions              │  │
│  │  • Services (бизнес-логика)    │  │  • promo_codes               │  │
│  │  • Scheduler (cron-задачи)     │  │  • admin_logs                │  │
│  │  • Webhook сервер (FastAPI)    │  │  • user_action_logs          │  │
│  │                                │  │                              │  │
│  │  Порт: :8443 (webhook/API)    │  │  Порт: 127.0.0.1:5432       │  │
│  └──────┬───────────┬─────────────┘  └──────────────────────────────┘  │
│         │           │                                                    │
│         ▼           ▼                                                    │
│  ┌────────────┐ ┌────────────────────┐                                  │
│  │  Marzban   │ │    Hysteria 2      │                                  │
│  │  Panel     │ │    Server          │                                  │
│  │            │ │                    │                                  │
│  │  VLESS     │ │  QUIC/UDP          │                                  │
│  │  VMess     │ │  Auth: userpass    │                                  │
│  │  Reality   │ │  Индивидуальные    │                                  │
│  │            │ │  пароли            │                                  │
│  │  API:      │ │  API:              │                                  │
│  │  :8000     │ │  127.0.0.1:25590   │                                  │
│  └────────────┘ └────────────────────┘                                  │
└──────────────────────────────────────────────────────────────────────────┘
          │
          ▼
┌──────────────────────┐    ┌──────────────────────┐
│   Telegram Bot API   │    │      ЮKassa          │
│                      │    │                      │
│  Polling / Webhook   │    │  Webhook:            │
│                      │    │  /webhook/yookassa   │
│  Порт: 443 (HTTPS)   │    │  :8443               │
└──────────────────────┘    └──────────────────────┘
```

### 1.2. Описание компонентов

| Компонент | Роль | Технология | Порты |
|-----------|------|------------|-------|
| **Telegram Bot** | Основной интерфейс: покупка подписок, управление ключами, уведомления | Python 3.11, aiogram 3.17 | `:8443` (webhook/API) |
| **PostgreSQL 16** | Хранение данных: пользователи, подписки, транзакции, промокоды | PostgreSQL + SQLAlchemy async | `127.0.0.1:5432` |
| **Marzban** | VPN-панель: управление пользователями VLESS/VMess, генерация ссылок подписки | Marzban (Xray Core) | `:8000` (API) |
| **Hysteria 2** | QUIC-based VPN сервер: высокоскоростной обход DPI на LTE/мобильных сетях | Hysteria 2 (QUIC) | `:443` (QUIC), `127.0.0.1:25590` (API) |
| **ЮKassa** | Обработка платежей: создание платежей, webhook-уведомления | ЮKassa API | — |

### 1.3. Принципы проектирования

1. **БД — источник истины.** Все изменения начинаются с базы данных, затем синхронизируются с внешними системами (Marzban, Hysteria2). Это исключает рассинхронизацию.

2. **Индивидуальная аутентификация Hysteria2.** Каждый пользователь имеет уникальный логин и пароль (`auth.type: userpass`). Это обеспечивает возможность отключения отдельных пользователей.

3. **Идемпотентность.** Операция активации подписки (`SubscriptionService.activate()`) проверяет статус транзакции и безопасна для повторных вызовов.

4. **Изоляция ответственности (SRP).** Handlers отвечают только за UI-логику. Вся бизнес-логика вынесена в services. Все внешние API-вызовы изолированы в клиентских модулях (marzban/client.py, hysteria/client.py).

5. **Защита в глубину.** Middleware-цепочка: RateLimit → BanCheck → ActivityLog. Валидация ввода на каждом уровне.

---

## 2. Структура проекта

```
telegram_bot_nologs/
│
├── main.py                      # Точка входа: инициализация бота, планировщика,
│                                #   FastAPI webhook-сервера, подключение middleware
│
├── config.py                    # Конфигурация: Pydantic BaseSettings,
│                                #   чтение из .env, вычисляемые свойства (PRICES)
│
├── constants.py                 # Константы: тарифы, статусы, URL, лимиты,
│                                #   паттерны, интервалы планировщика
│
├── texts.py                     # Все пользовательские тексты и подписи кнопок
│                                #   (T — тексты, BTN — кнопки)
│
├── exceptions.py                # Иерархия кастомных исключений
│                                #   (VPNBotError → MarzbanError, HysteriaError, ...)
│
├── requirements.txt             # Python-зависимости (aiogram, sqlalchemy,
│                                #   httpx, yookassa, fastapi, bcrypt, pyyaml, ...)
│
├── Dockerfile                   # Контейнер бота (Python 3.11-slim)
│
├── docker-compose.yml           # PostgreSQL + Telegram Bot (основной compose)
│
├── .env.example                 # Шаблон переменных окружения с комментариями
│
│
├── database/                    # ══ СЛОЙ ДАННЫХ ══
│   ├── models.py                #   SQLAlchemy модели: User, Subscription,
│   │                            #   Transaction, PromoCode, AdminLog, UserActionLog
│   ├── crud.py                  #   CRUD-операции: все запросы к БД
│   └── engine.py                #   Движок SQLAlchemy + авто-миграции
│
│
├── handlers/                    # ══ ОБРАБОТЧИКИ (UI слой) ══
│   ├── start.py                 #   /start, /help, /link — приветствие, навигация,
│   │                            #   привязка Telegram ↔ сайт
│   ├── subscription.py          #   Покупка подписки, тестовый доступ, оплата
│   ├── key.py                   #   Получение VPN-ключей (VLESS, Hysteria2, QR)
│   ├── promo.py                 #   Ввод промокодов
│   ├── info.py                  #   Инструкции по подключению (iOS/Android/Win/Mac)
│   ├── admin.py                 #   Админ-панель: /admin, /sync_users,
│   │                            #   /check_hysteria, выдача ключей, рассылка
│   └── payments_callback.py     #   Проверка статуса оплаты (legacy)
│
│
├── services/                    # ══ БИЗНЕС-ЛОГИКА ══
│   ├── vpn_service.py           #   VPNService: управление пользователями Marzban
│   │                            #   и Hysteria2, генерация ссылок
│   ├── subscription_service.py  #   SubscriptionService: активация подписок,
│   │                            #   тестовый доступ, отправка ключей
│   ├── payment_service.py       #   PaymentService: создание платежей,
│   │                            #   валидация промокодов, расчёт цен
│   └── user_service.py          #   UserService: создание/бан пользователей,
│                                #   проверка admin
│
│
├── marzban/                     # ══ ИНТЕГРАЦИЯ С MARZBAN ══
│   ├── __init__.py              #   Экспорт клиента
│   ├── client.py                #   AsyncClient: create_user, get_user,
│   │                            #   update_user, delete_user, get_inbounds
│   └── schemas.py               #   Pydantic-схемы: Inbound,
│                                #   MarzbanUserResponse, SystemStats
│
│
├── hysteria/                    # ══ ИНТЕГРАЦИЯ С HYSTERIA2 ══
│   ├── __init__.py              #   Экспорт клиента + init_hysteria_client()
│   ├── client.py                #   AsyncClient: add_client, update_client,
│   │                            #   delete_client, get_clients, generate_hysteria_link
│   ├── user_manager.py          #   HysteriaUserManager: управление пользователями
│   │                            #   через config.yaml userpass (add/remove/restart)
│   ├── config.yaml              #   Конфигурация сервера Hysteria2
│   ├── docker-compose.yml       #   Docker Compose для Hysteria2
│   ├── setup.sh                 #   Скрипт первоначальной настройки
│   ├── users.txt                #   Файл пользователей (backward compatibility)
│   └── certs/                   #   TLS-сертификаты (git-ignored)
│
│
├── payments/                    # ══ ПЛАТЕЖНАЯ СИСТЕМА ══
│   └── yookassa.py              #   Интеграция с ЮKassa: create_payment,
│                                #   check_payment_status, register_yookassa_webhook,
│                                #   verify_webhook_ip
│
│
├── webhook/                     # ══ WEBHOOK / REST API СЕРВЕР ══
│   └── server.py                #   FastAPI-приложение:
│                                #   • /webhook/yookassa — обработка платежей
│                                #   • /api/auth/* — регистрация, логин, JWT
│                                #   • /api/user/* — статус, ключи, транзакции
│                                #   • /api/payment/create — создание платежа
│                                #   • /health — healthcheck
│
│
├── scheduler/                   # ══ ФОНОВЫЕ ЗАДАЧИ ══
│   ├── notifications.py         #   check_subscriptions: напоминания (3д, 1д),
│   │                            #   деактивация истёкших
│   ├── payment_checker.py       #   check_pending_payments: проверка зависших
│   │                            #   платежей (каждые 2 мин)
│   └── cleanup.py               #   cleanup_expired: очистка истёкших подписок,
│                                #   cleanup_expired_test_users: очистка trial
│
│
├── keyboards/                   # ══ КЛАВИАТУРЫ ══
│   ├── main_menu.py             #   Reply-клавиатура главного меню
│   ├── subscription.py          #   Inline-клавиатуры: тарифы, оплата, ключи
│   └── admin.py                 #   Inline-клавиатура админ-панели
│
│
├── middleware/                   # ══ БЕЗОПАСНОСТЬ ══
│   ├── access_control.py        #   BanCheckMiddleware, AdminCheckMiddleware
│   ├── rate_limit.py            #   RateLimitMiddleware (антифлуд)
│   ├── suspicious_activity.py   #   SuspiciousActivityLogger
│   └── activity_log.py          #   UserActivityLogMiddleware
│
│
├── utils/                       # ══ УТИЛИТЫ ══
│   ├── formatters.py            #   Форматирование цен и дат
│   ├── qr_generator.py         #   Генерация QR-кодов (qrcode + Pillow)
│   └── security.py              #   Санитизация ввода, валидация IP,
│                                #   escape Markdown
│
│
├── scripts/                     # ══ СКРИПТЫ ══
│   ├── backup.sh                #   Бэкап БД
│   ├── deploy.sh                #   Деплой на сервер
│   └── expire_test.py           #   Тестовый скрипт проверки истечения
│
│
├── tests/                       # ══ ТЕСТЫ ══
│   ├── conftest.py              #   Фикстуры
│   └── test_deactivate.py       #   Тесты деактивации VPN
│
│
├── data/                        # Данные SQLite (git-ignored, используется при dev)
├── logs/                        # Логи (git-ignored)
├── backups/                     # Бэкапы (git-ignored)
└── docs/                        # Документация
    ├── ARCHITECTURE.md          # ← Этот файл
    ├── api.md                   # REST API документация
    ├── bot.md                   # Документация Telegram-бота
    ├── database.md              # Схема базы данных
    ├── deployment.md            # Инструкция по деплою
    └── security_checklist.md    # Чеклист безопасности
```

### 2.1. Ключевые модули — краткое описание

| Модуль | Назначение |
|--------|-----------|
| `services/vpn_service.py` | **Центральный модуль VPN-управления.** Создаёт/обновляет/деактивирует пользователей в Marzban и Hysteria2. Генерирует ссылки VLESS и Hysteria2. Все внешние VPN-операции проходят через него. |
| `services/subscription_service.py` | **Оркестратор жизненного цикла подписок.** Единственное место, где создаётся и активируется подписка. Координирует VPNService, PaymentService и БД. |
| `hysteria/user_manager.py` | **Менеджер пользователей Hysteria2.** Управляет секцией `userpass` в `config.yaml`, перезапускает контейнер Docker при изменениях. |
| `webhook/server.py` | **FastAPI-сервер.** Обрабатывает webhook'и ЮKassa, предоставляет REST API для сайта (регистрация, JWT-аутентификация, создание платежей, получение ключей). |
| `scheduler/` | **Фоновые задачи.** Напоминания об окончании подписки, проверка зависших платежей, очистка истёкших trial-пользователей. |

---

## 3. Настройка окружения

### 3.1. Требования к серверу

| Параметр | Минимальный | Рекомендуемый |
|----------|-------------|---------------|
| **ОС** | Debian 12 (Bookworm) | Debian 12 |
| **CPU** | 1 vCPU | 2+ vCPU |
| **RAM** | 1 GB | 2+ GB |
| **Диск** | 10 GB | 20+ GB SSD |
| **Сеть** | 100 Mbps | 1+ Gbps |
| **Docker** | 24+ | Последняя стабильная |
| **Docker Compose** | v2+ | v2+ |

**Обязательные порты:**

| Порт | Протокол | Назначение | Доступ |
|------|----------|------------|--------|
| `443` | **UDP** | Hysteria2 (QUIC) | Внешний (клиенты) |
| `443` | TCP | TLS для подписок/Marzban | Внешний (клиенты) |
| `8443` | TCP | Webhook ЮKassa + REST API | Внешний (ЮKassa) |
| `8000` | TCP | Marzban API | Только localhost |
| `25590` | TCP | Hysteria2 API | Только localhost |
| `5432` | TCP | PostgreSQL | Только localhost |

### 3.2. Переменные окружения

Полный список переменных с описанием. Все переменные задаются в файле `.env`.

```bash
# ══════════════════════════════════════════════════════════════
# TELEGRAM
# ══════════════════════════════════════════════════════════════

# Токен бота от @BotFather
# Формат: <число>:<строка>
BOT_TOKEN=<your_bot_token>

# Telegram ID администраторов через запятую
# Админы получают уведомления о покупках, имеют доступ к /admin
ADMIN_IDS=<your_admin_ids>

# ══════════════════════════════════════════════════════════════
# MARZBAN (VLESS/VMess VPN-сервер)
# ══════════════════════════════════════════════════════════════

# Внутренний URL API Marzban (без слэша на конце)
# Используется для REST-вызовов от бота к Marzban
MARZBAN_URL=http://127.0.0.1:8000

# Публичный URL для ссылок подписки (HTTPS, доступен клиентам)
# Бот формирует ссылки вида: https://your-domain.com/sub/tg_123456789
MARZBAN_SUBSCRIPTION_URL=https://your-domain.com

# Логин/пароль администратора Marzban (для получения JWT-токена API)
MARZBAN_USERNAME=<your_marzban_username>
MARZBAN_PASSWORD=<your_marzban_password>

# ══════════════════════════════════════════════════════════════
# HYSTERIA 2 — API (управление клиентами)
# ══════════════════════════════════════════════════════════════

# URL API Hysteria2 (только localhost — API не доступен извне)
HYSTERIA_API_URL=http://127.0.0.1:25590

# Пароль API Hysteria2 (совпадает с полем password в секции api config.yaml)
HYSTERIA_API_PASSWORD=<your_api_password>

# ══════════════════════════════════════════════════════════════
# HYSTERIA 2 — Клиентские (генерация ссылок подписки)
# ══════════════════════════════════════════════════════════════

# Пароль аутентификации (используется для генерации hysteria2:// ссылок)
# ВАЖНО: В текущей реализации каждый пользователь имеет уникальный пароль,
# хранящийся в БД (hysteria_password). Это значение используется как fallback.
HYSTERIA_AUTH_PASSWORD=your_hysteria_auth_password

# Публичный домен сервера Hysteria2
HYSTERIA_SERVER_HOST=your-domain.com

# Порт сервера (обычно 443)
HYSTERIA_SERVER_PORT=443

# TLS SNI (обычно совпадает с доменом)
HYSTERIA_SNI=your-domain.com

# Пропуск проверки TLS-сертификата (true для self-signed сертификатов)
# В production рекомендуется false с Let's Encrypt
HYSTERIA_INSECURE=true

# ══════════════════════════════════════════════════════════════
# YOOKASSA (платёжная система)
# ══════════════════════════════════════════════════════════════

# ID магазина в ЮKassa
YOOKASSA_SHOP_ID=

# Секретный ключ ЮKassa
# Тестовый ключ: test_xxxxx
# Боевой ключ: live_xxxxx
YOOKASSA_SECRET_KEY=

# Режим тестовых платежей (True — тестовые, False — боевые)
YOOKASSA_TEST_MODE=True

# URL редиректа после успешной оплаты (ссылка на Telegram-канал)
https://your-domain.com/webhook/yookassa=https://your-domain.com

# ══════════════════════════════════════════════════════════════
# WEBHOOK / API СЕРВЕР
# ══════════════════════════════════════════════════════════════

# Публичный URL webhook'а ЮKassa (должен быть HTTPS)
# ЮKassa отправляет POST-запросы сюда при статусе платежа
WEBHOOK_HOST=https://your-domain.com/webhook/yookassa

# Порт FastAPI-сервера (внутри контейнера, наружу пробрасывается через host-сеть)
WEBHOOK_PORT=8443

# ══════════════════════════════════════════════════════════════
# POSTGRESQL
# ══════════════════════════════════════════════════════════════

# Имя БД (для docker-compose PostgreSQL)
POSTGRES_DB=vpn_bot

# Пользователь PostgreSQL
POSTGRES_USER=vpn_bot

# Пароль PostgreSQL (ПОМЕНЯЙТЕ в production!)
POSTGRES_PASSWORD=<your_db_password>

# URL подключения для SQLAlchemy (asyncpg драйвер)
# Формат: postgresql+asyncpg://user:pass@host:5432/dbname
DATABASE_URL=postgresql+asyncpg://vpn_bot:<your_db_password>@127.0.0.1:5432/vpn_bot

# ══════════════════════════════════════════════════════════════
# ТЕСТОВЫЙ ДОСТУП
# ══════════════════════════════════════════════════════════════

# Лимит трафика тестового доступа (GB)
TEST_TRAFFIC_LIMIT_GB=5

# Длительность тестового доступа (часы)
TEST_DURATION_HOURS=6

# ══════════════════════════════════════════════════════════════
# ЦЕНЫ (₽)
# ══════════════════════════════════════════════════════════════

PRICE_1D=20
PRICE_30D=200
PRICE_60D=350
PRICE_90D=490
PRICE_180D=990
PRICE_365D=2000

# ══════════════════════════════════════════════════════════════
# CORS / ВЕБ-РАСШИРЕНИЕ
# ══════════════════════════════════════════════════════════════

# Разрешённые origins для CORS (через запятую или *)
ALLOWED_ORIGINS=https://your-domain.com

# API токен для legacy REST API эндпоинта (/api/v1/user/<id>/status)
WEB_API_TOKEN=<your_api_token>

# ══════════════════════════════════════════════════════════════
# ЛОГИРОВАНИЕ
# ══════════════════════════════════════════════════════════════

# Уровень логирования: DEBUG / INFO / WARNING / ERROR
LOG_LEVEL=INFO
```

### 3.3. Пример .env файла

```bash
# Скопируйте .env.example
cp .env.example .env

# Отредактируйте
nano .env
```

> ⚠️ **ВАЖНО:** Никогда не коммитьте файл `.env` в репозиторий. Он уже добавлен в `.gitignore`.

---

## 4. Инструкция по развертыванию (production)

### 4.1. Установка Docker и Docker Compose на Debian 12

```bash
# Обновляем систему
sudo apt update && sudo apt upgrade -y

# Устанавливаем Docker
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Проверяем
docker --version
docker compose version

# Добавляем текущего пользователя в группу docker
sudo usermod -aG docker $USER
```

### 4.2. Клонирование репозитория

```bash
cd /opt
git clone https://github.com/your-username/nologs-bot-docs.git telegram_bot_nologs
cd telegram_bot_nologs
```

### 4.3. Настройка .env

```bash
cp .env.example .env
nano .env
```

Заполните все переменные, как описано в разделе [3.2](#32-переменные-окружения).

### 4.4. Генерация SSL-сертификатов

#### Для Hysteria2 (обязательно)

**Вариант A: Let's Encrypt (рекомендуется для production)**

```bash
# Устанавливаем certbot
sudo apt install -y certbot

# Получаем сертификат
sudo certbot certonly --standalone -d your-domain.com

# Копируем в директорию Hysteria2
mkdir -p hysteria/certs
sudo cp /etc/letsencrypt/live/your-domain.com/fullchain.pem hysteria/certs/fullchain.pem
sudo cp /etc/letsencrypt/live/your-domain.com/privkey.pem hysteria/certs/privkey.pem
sudo chown -R $USER:$USER hysteria/certs/
```

**Вариант B: Self-signed (только для тестирования)**

```bash
cd hysteria
sudo bash setup.sh
# Введите IP сервера и домен при запросе
cd ..
```

#### Автообновление сертификатов (Let's Encrypt)

```bash
# Добавляем cron-задачу для обновления
echo "0 3 * * * certbot renew --quiet --deploy-hook 'docker restart hysteria2'" | sudo crontab -
```

### 4.5. Запуск всех сервисов

#### Шаг 1: Запуск Hysteria2

```bash
cd hysteria
docker compose up -d
cd ..

# Проверяем статус
docker logs hysteria2 --tail 20
```

#### Шаг 2: Запуск PostgreSQL и бота

```bash
docker compose up -d --build

# Проверяем логи
docker compose logs -f bot
```

### 4.6. Настройка webhook в ЮKassa

1. Войдите в [личный кабинет ЮKassa](https://yookassa.ru/my/shop-settings)
2. Перейдите в **Настройки → Webhook'и**
3. Нажмите **Подключить webhook**
4. Введите URL: `https://your-domain.com/webhook/yookassa`
5. Выберите события:
   - ✅ `payment.succeeded`
   - ✅ `payment.canceled`
6. Сохраните

> Бот автоматически регистрирует webhook при запуске через API ЮKassa (функция `register_yookassa_webhook()`).

### 4.7. Проверка работоспособности

```bash
# 1. Проверка healthcheck
curl -k https://your-domain.com:8443/health
# Ожидаемый ответ: {"status":"ok","bot":"running","db":"connected"}

# 2. Проверка PostgreSQL
docker compose exec postgres psql -U vpn_bot -d vpn_bot -c "\dt"
# Должны увидеть таблицы: users, subscriptions, transactions, promo_codes, admin_logs, user_action_logs

# 3. Проверка Hysteria2
curl http://127.0.0.1:25590/login -X POST -d '{"password":"<your_api_password>"}'
# Должны получить HTTP 200

# 4. Проверка бота в Telegram
# Отправьте /start боту — должны получить приветственное сообщение

# 5. Проверка логов
docker compose logs bot --tail 50
```

---

## 5. Интеграция с Marzban

### 5.1. Как работает API-клиент

Клиент Marzban (`marzban/client.py`) — это async-обёртка над REST API Marzban с автоматической аутентификацией.

```python
class MarzbanClient:
    def __init__(self):
        self.base_url = config.MARZBAN_URL  # http://127.0.0.1:8000
        self._token: Optional[str] = None
        self._client = httpx.AsyncClient(timeout=30.0)
```

**Механизм аутентификации:**
- При первом запросе клиент получает JWT-токен через `POST /api/admin/token`
- Токен автоматически обновляется при получении `401 Unauthorized`
- Каждый запрос содержит заголовок `Authorization: Bearer <token>`

**Основные методы:**

| Метод | HTTP | Эндпоинт | Описание |
|-------|------|----------|----------|
| `get_token()` | POST | `/api/admin/token` | Получение JWT-токена |
| `create_user(username, expire, data_limit)` | POST | `/api/user` | Создание пользователя с inbounds |
| `get_user(username)` | GET | `/api/user/{username}` | Получение данных пользователя |
| `update_user(username, expire, data_limit, status)` | PUT | `/api/user/{username}` | Обновление пользователя |
| `delete_user(username)` | DELETE | `/api/user/{username}` | Удаление пользователя |
| `get_users(offset, limit)` | GET | `/api/users` | Список пользователей |
| `get_inbounds()` | GET | `/api/inbounds` | Список доступных inbounds |
| `get_system_stats()` | GET | `/api/system` | Статистика сервера |

### 5.2. Создание пользователя в Marzban при активации подписки

При активации подписки вызывается `VPNService.ensure_marzban_user()`:

```
SubscriptionService.activate()
  └─► VPNService.ensure_marzban_user(user, plan_days)
        ├─► generate_marzban_username(telegram_id)  → "tg_123456789"
        ├─► marzban_client.get_user(username)        → проверка существования
        │     ├─ Если существует → marzban_client.update_user(expire, status)
        │     └─ Если нет → marzban_client.create_user(username, expire, limit)
        └─► crud.set_marzban_username(user.id, username)  → сохранение в БД
```

**Формирование имени пользователя:** `tg_<telegram_id>` (только латинские буквы, цифры, подчёркивание).

**При создании пользователя Marzban:**
1. Запрашиваются все доступные inbounds (`GET /api/inbounds`)
2. Формируется маппинг `proxies` (по протоколам) и `inbounds` (по тегам)
3. Пользователь привязывается ко всем доступным протоколам (VLESS, VMess)
4. Устанавливается `expire` (Unix timestamp) и `data_limit` (0 = без ограничений, для trial — `TEST_TRAFFIC_LIMIT_GB * 1024^3`)

### 5.3. Синхронизация и восстановление

**Команда `/sync_users`** (доступна админу):

1. Получает всех пользователей из БД с активными подписками
2. Получает список пользователей из Marzban (`GET /api/users`)
3. Сравнивает: если пользователь есть в БД, но нет в Marzban — восстанавливает
4. При восстановлении вычисляет оставшиеся дни подписки и создаёт/обновляет пользователя

```bash
# Запуск синхронизации через Telegram
# /sync_users
```

---

## 6. Интеграция с Hysteria2

### 6.1. Переход с общего ключа на индивидуальную аутентификацию

#### Проблема (было)

Ранее Hysteria2 использовал **общий ключ** (`password`) для всех пользователей. Это означало:

- Все клиенты аутентифицировались одним и тем же паролем
- Невозможно отключить конкретного пользователя
- Невозможно отследить использование по пользователям
- Утечка ключа = компрометация всех пользователей

#### Решение (стало)

Переход на **индивидуальную аутентификацию** (`auth.type: userpass`), где:

- Для каждого пользователя создаётся уникальный логин (`hysteria_tg_<marzban_username>`) и пароль (`secrets.token_hex(16)`)
- Логин и пароль хранятся в БД (`users.hysteria_client_id`, `users.hysteria_password`)
- Пароли генерируются криптографически стойкие: 32 hex-символа (128 бит энтропии)
- Деактивация пользователя = удаление из `config.yaml` + перезапуск контейнера

**Преимущества:**
- Возможность отключить конкретного пользователя без воздействия на остальных
- Каждый пользователь аутентифицируется уникально
- При утечке пароля затронут только один пользователь

### 6.2. Конфигурация Hysteria2 (config.yaml)

```yaml
# ══════════════════════════════════════════════════════════════
# ACL (Access Control List) — ограничения скорости
# ══════════════════════════════════════════════════════════════
acl:
  users:
    - policy:
        speed:
          down: 100 mbps    # Максимальная скорость скачивания
          up: 100 mbps      # Максимальная скорость загрузки
      username: '*'          # Применяется ко всем пользователям (* = wildcard)

# ══════════════════════════════════════════════════════════════
# API — удалённое управление сервером
# ══════════════════════════════════════════════════════════════
api:
  listen: 127.0.0.1:25590    # Только localhost! Не открывать наружу!
  password: <API_PASSWORD>    # Пароль для доступа к API (совпадает с HYSTERIA_API_PASSWORD)

# ══════════════════════════════════════════════════════════════
# AUTH — аутентификация клиентов
# ══════════════════════════════════════════════════════════════
auth:
  type: userpass              # Тип: индивидуальные логин/пароль
  userpass:                   # Секция пользователей (управляется ботом)
    hysteria_tg_123456789: a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2
    # ^^^ Формат: <логин>: <пароль>
    # Логин = "hysteria_tg_<marzban_username>"
    # Пароль = secrets.token_hex(16) — уникальный для каждого пользователя

# ══════════════════════════════════════════════════════════════
# LISTEN — порт прослушивания
# ══════════════════════════════════════════════════════════════
listen: :443                  # QUIC/UDP на порту 443

# ══════════════════════════════════════════════════════════════
# LOG — логирование
# ══════════════════════════════════════════════════════════════
log:
  level: info                 # Уровень: debug, info, warn, error

# ══════════════════════════════════════════════════════════════
# MASQUERADE — маскировка трафика (выглядит как обычный сайт)
# ══════════════════════════════════════════════════════════════
masquerade:
  type: string                # Тип: статический HTML-контент
  string:
    content: '<!DOCTYPE html>...'  # HTML-страница для маскировки
    headers:
      Content-Type: text/html

# ══════════════════════════════════════════════════════════════
# OUTBOUNDS — исходящие соединения
# ══════════════════════════════════════════════════════════════
outbounds:
  - name: default
    type: direct              # Прямое подключение (без прокси)

# ══════════════════════════════════════════════════════════════
# QUIC — настройки протокола QUIC
# ══════════════════════════════════════════════════════════════
quic:
  disablePathMTUDiscovery: false     # Обнаружение MTU (важно для мобильных)
  initConnReceiveWindow: 20971520    # Начальный окно приёма соединения (20 MB)
  initStreamReceiveWindow: 8388608   # Начальный окно приёма потока (8 MB)
  maxConnReceiveWindow: 20971520     # Максимальное окно приёма соединения
  maxIdleTimeout: 30s                # Максимальное время простоя соединения
  maxIncomingStreams: 1024            # Максимум входящих потоков
  maxStreamReceiveWindow: 8388608    # Максимальное окно приёма потока

# ══════════════════════════════════════════════════════════════
# TLS — сертификаты
# ══════════════════════════════════════════════════════════════
tls:
  cert: /etc/hysteria/certs/fullchain.pem   # Сертификат (Let's Encrypt)
  key: /etc/hysteria/certs/privkey.pem       # Приватный ключ
```

### 6.3. API-клиент Hysteria2

Клиент (`hysteria/client.py`) предоставляет методы для управления клиентами через REST API.

**Основные методы:**

| Метод | HTTP | Эндпоинт | Описание |
|-------|------|----------|----------|
| `_authenticate()` | POST | `/login` | Авторизация по API-паролю |
| `add_client(name, password, bandwidth, expire)` | POST | `/api/clients` | Добавление клиента |
| `update_client(client_id, ...)` | PUT | `/api/clients/{id}` | Обновление клиента |
| `delete_client(client_id)` | DELETE | `/api/clients/{id}` | Удаление клиента |
| `get_clients()` | GET | `/api/clients` | Список всех клиентов |
| `get_client_by_name(name)` | GET | `/api/clients` | Поиск клиента по имени |
| `get_traffic()` | GET | `/api/traffic` | Статистика трафика |
| `create_or_update_client(name, ...)` | — | — | Идемпотентное создание/обновление |

**Механизм аутентификации:**
- Клиент отправляет `POST /login` с `{"password": "<API_PASSWORD>"}`
- При `401 Unauthorized` автоматически перевыполняет авторизацию

### 6.4. Создание логинов и паролей

При активации подписки вызывается `VPNService.activate_hysteria()`:

```python
# 1. Формирование логина
hysteria_username = f"hysteria_{marzban_username}"
# Результат: "hysteria_tg_123456789"

# 2. Генерация уникального пароля
client_password = secrets.token_hex(16)
# Результат: "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2"

# 3. Добавление в config.yaml через HysteriaUserManager
HysteriaUserManager.add_user(hysteria_username, client_password)
# Это обновляет config.yaml → перезапускает контейнер

# 4. Сохранение в БД
crud.set_hysteria_client(user.id, hysteria_username, client_password)
```

### 6.5. Формирование ссылки Hysteria2

Формат: `hysteria2://<password>@<host>:<port>?<params>#<name>`

```python
# Пример:
hysteria2://a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2@your-domain.com:443?insecure=1#NoLogs-hysteria_tg_123456789

# Генерация через функцию:
def generate_hysteria_link(password, server_host, server_port, sni, name, insecure):
    url = f"hysteria2://{password}@{server_host}:{server_port}"
    if sni != server_host:
        url += f"?sni={sni}"
    url += f"&insecure={'1' if insecure else '0'}"
    url += f"#{name}"
    return url
```

### 6.6. Деактивация при истечении подписки

При деактивации вызывается `VPNService.deactivate_vpn_user()`:

```python
# 1. Удаление пользователя из config.yaml
HysteriaUserManager.remove_user(user.hysteria_client_id)
# Это обновляет config.yaml и перезапускает контейнер

# 2. Если пользователей не осталось — добавляется dummy "_disabled"
#    (Hysteria2 требует хотя бы одну запись в userpass)
```

**Важные детали:**
- При удалении последнего реального пользователя добавляется заглушка `_disabled` с случайным паролем
- При добавлении нового пользователя заглушка `_disabled` автоматически удаляется
- Перезапуск контейнера прерывает все активные QUIC-сессии удалённых пользователей

---

## 7. Платёжная интеграция (ЮKassa)

### 7.1. Создание платежа

```python
# payments/yookassa.py
async def create_payment(amount, plan_days, telegram_user_id, description):
    payment_data = {
        "amount": {
            "value": f"{amount:.2f}",
            "currency": "RUB",
        },
        "confirmation": {
            "type": "redirect",
            "return_url": config.https://your-domain.com/webhook/yookassa,
        },
        "capture": True,           # Автоматический захват средств
        "test": config.YOOKASSA_TEST_MODE,
        "description": description,
        "metadata": {
            "telegram_user_id": str(telegram_user_id),  # Для идентификации
            "plan_days": str(plan_days),                  # Для активации
        },
    }
    payment = YKPayment.create(payment_data, idempotence_key)
    return {
        "payment_id": payment.id,
        "confirmation_url": payment.confirmation.confirmation_url,
    }
```

**Метаданные** (`metadata`) передаются в ЮKassa и доступны в webhook'е. Это позволяет при получении `payment.succeeded` идентифицировать пользователя и план.

### 7.2. Webhook: эндпоинт и обработка

**Эндпоинт:** `POST /webhook/yookassa`

**Обработка:**

1. **Верификация IP.** Проверяется, что запрос пришёл из IP-диапазонов ЮKassa:
   ```
   185.71.76.0/27, 185.71.77.0/27, 77.75.153.0/25,
   77.75.156.11, 77.75.156.35, 77.75.154.128/25, 2a02:5180::/32
   ```

2. **Парсинг тела.** Извлекаются `event` и `object.id` (payment_id).

3. **Обработка события `payment.succeeded`:**
   ```
   Найти транзакцию по payment_id
   └─► Если транзакция в статусе "pending":
         ├─► Найти пользователя по user_id
         ├─► SubscriptionService.activate(user, plan_days, transaction_id)
         │     ├─► VPNService.ensure_marzban_user() — создание/обновление в Marzban
         │     ├─► VPNService.activate_hysteria() — добавление в Hysteria2
         │     ├─► crud.create_subscription() — создание записи подписки
         │     ├─► crud.complete_transaction() — пометка транзакции как завершённой
         │     └─► increment_promo_usage() — учёт промокода
         ├─► SubscriptionService.send_activation_message() — отправка ключей
         └─► send_admin_payment_notification() — уведомление админу
   ```

4. **Обработка события `payment.canceled`:**
   ```
   Найти транзакцию → crud.fail_transaction() → уведомление пользователю
   ```

### 7.3. Регистрация webhook

При запуске бота вызывается `register_yookassa_webhook()`:

```python
# Регистрируются три события:
for event in ["payment.succeeded", "payment.canceled", "payment.waiting_for_capture"]:
    YKWebhook.add({"event": event, "url": webhook_url})
```

Операция **идемпотентна**: если webhook уже зарегистрирован, ЮKassa вернёт 409 (Conflict), который игнорируется.

---

## 8. Управление пользователями и подписками

### 8.1. Модель данных

```
┌─────────────────────┐
│       users         │
├─────────────────────┤
│ id                  │ PK, Integer, autoincrement
│ telegram_id         │ BigInteger, unique, nullable (для site-only юзеров)
│ username            │ String(128), nullable
│ first_name          │ String(256), NOT NULL
│ created_at          │ DateTime, default=utcnow
│ is_banned           │ Boolean, default=False
│ marzban_username    │ String(128), nullable — "tg_<telegram_id>"
│ hysteria_client_id  │ String(128), nullable — "hysteria_tg_<marzban_username>"
│ hysteria_password   │ String(256), nullable — уникальный пароль
│ site_login          │ String(64), unique, nullable
│ site_password_hash  │ String(256), nullable (bcrypt)
│ site_registered_at  │ DateTime, nullable
│ referrer_id         │ FK → users.id, nullable
└─────────────────────┘

┌─────────────────────────┐
│     subscriptions       │
├─────────────────────────┤
│ id                      │ PK
│ user_id                 │ FK → users.id
│ plan_days               │ Integer (0=trial, 1/30/60/90/180/365)
│ started_at              │ DateTime
│ expires_at              │ DateTime
│ is_active               │ Boolean, default=True
│ is_trial                │ Boolean, default=False
│ reminded_3d             │ Boolean — напоминание за 3 дня
│ reminded_1d             │ Boolean — напоминание за 1 день
│ transaction_id          │ FK → transactions.id, nullable
└─────────────────────────┘

┌─────────────────────────┐
│     transactions        │
├─────────────────────────┤
│ id                      │ PK
│ user_id                 │ FK → users.id
│ amount                  │ Float (0 для trial и выдачи админом)
│ plan_days               │ Integer
│ payment_id              │ String — ID платежа в ЮKassa
│ idempotence_key         │ String, unique — защита от дублей
│ status                  │ String: pending / completed / failed / canceled
│ promo_code_id           │ FK → promo_codes.id, nullable
│ created_at              │ DateTime
│ completed_at            │ DateTime, nullable
└─────────────────────────┘

┌─────────────────────────┐
│     promo_codes         │
├─────────────────────────┤
│ id                      │ PK
│ code                    │ String, unique (UPPER)
│ discount_percent        │ Integer (0-100)
│ free_days               │ Integer
│ plan_days               │ Integer, nullable (None = любой тариф)
│ max_uses                │ Integer
│ used_count              │ Integer
│ expires_at              │ DateTime, nullable
│ is_active               │ Boolean
│ created_by_admin_id     │ BigInteger
└─────────────────────────┘

┌─────────────────────────┐
│     admin_logs          │
├─────────────────────────┤
│ id                      │ PK
│ admin_telegram_id       │ BigInteger
│ action                  │ String (grant_key, ban, unban, ...)
│ target_user_id          │ Integer, nullable
│ details                 │ Text, nullable
│ created_at              │ DateTime
└─────────────────────────┘

┌─────────────────────────┐
│   user_action_logs      │
├─────────────────────────┤
│ id                      │ PK
│ user_id                 │ FK → users.id, nullable
│ telegram_id             │ BigInteger
│ action                  │ String (start, buy, key, test, ...)
│ callback_data           │ String, nullable
│ message_text            │ Text, nullable
│ handler_name            │ String, nullable
│ created_at              │ DateTime
└─────────────────────────┘
```

### 8.2. Логика работы с подписками

#### Создание платной подписки

```
Пользователь нажимает "Купить подписку"
  └─► handler: show_plans() → plan_selected() → proceed_to_payment()
        ├─► PaymentService.calculate_price() — расчёт с учётом промокода
        ├─► PaymentService.get_pending_or_create() — создание платежа в ЮKassa
        │     └─► payments/yookassa.py: create_payment()
        │           → Возвращает confirmation_url (ссылка на оплату)
        └─► Ожидание webhook от ЮKassa...
              └─► webhook/server.py: yookassa_webhook()
                    └─► SubscriptionService.activate()
                          ├─► VPNService.ensure_marzban_user() → создание в Marzban
                          ├─► VPNService.activate_hysteria() → добавление в Hysteria2
                          ├─► crud.create_subscription() → запись в БД
                          └─► send_activation_message() → отправка ключей в Telegram
```

#### Продление подписки

При продлении новый платёж создаётся по той же цепочке. При активации:
- Если есть активная подписка — она деактивируется (`is_active = false`)
- Создаётся новая подписка с новой датой истечения
- Пользователи Marzban/Hysteria2 обновляются (истечение продлевается)

#### Создание тестовой подписки

```
Пользователь нажимает "Тестовый доступ"
  └─► SubscriptionService.activate_trial()
        ├─► Проверка: нет ли активной платной подписки (блокировка)
        ├─► Проверка: не был ли trial уже использован
        │     (ищем completed-транзакцию с plan_days=0)
        ├─► VPNService.ensure_marzban_user(is_trial=True)
        │     → лимит трафика: TEST_TRAFFIC_LIMIT_GB * 1024^3
        ├─► VPNService.activate_hysteria()
        ├─► crud.create_subscription(is_trial=True, expires=now + TEST_DURATION_HOURS)
        └─► Ключи отправляются пользователю
```

### 8.3. Обработка истечения подписок

Периодическая задача `check_subscriptions` (каждые 60 минут):

```
Для каждой активной подписки:
  ├─► Если expires_at <= now (истекла):
  │     ├─► crud.deactivate_subscription()
  │     ├─► Проверка: есть ли ДРУГАЯ активная подписка?
  │     │     ├─► Да → НЕ деактивируем VPN (важно для trial + paid)
  │     │     └─► Нет → VPNService.deactivate_vpn_user()
  │     │               ├─► Marzban: status=disabled, expire=0, data_limit=0
  │     │               └─► Hysteria2: remove_user() + restart container
  │     └─► Уведомление пользователю
  │
  ├─► Если осталось <= 3 дня и > 1 дня и НЕ напоминали:
  │     └─► Отправка напоминания (reminded_3d = true)
  │
  └─► Если осталось <= 1 дня и > 0 и НЕ напоминали:
        └─► Отправка напоминания (reminded_1d = true)
```

### 8.4. Важное правило: приоритет БД

> ⚠️ **При истечении тестовой подписки, если есть активная платная — пользователь НЕ удаляется из внешних систем.**

Это реализовано через метод `crud.has_other_active_subscription()`. Логика:
- При деактивации любой подписки проверяется, есть ли у пользователя другие активные подписки
- Если есть — VPN-доступ НЕ деактируется
- Это предотвращает ситуацию, когда истечение trial убивает активную платную подписку

---

## 9. Административные функции

### 9.1. Команды для админа

| Команда / Действие | Описание |
|---------------------|----------|
| `/admin` | Открытие админ-панели (inline-клавиатура) |
| `/sync_users` | Синхронизация БД ↔ Marzban: восстановление отсутствующих пользователей |
| `/check_hysteria` | Проверка статуса Hysteria2 (API, пользователи, Docker-контейнер) |
| **📊 Статистика** | Кнопка в админ-панели: общее кол-во пользователей, активные подписки, выручка |
| **👥 Пользователи** | Список пользователей (первые 30) |
| **🔑 Выдача ключа** | Ручная выдача подписки пользователю (FSM: ввод ID → выбор тарифа) |
| **🎁 Промокоды** | Создание и просмотр промокодов (скидка %, бонусные дни, ограничение по тарифу) |
| **📢 Рассылка** | Массовая рассылка сообщений всем пользователям |
| **🚫 Бан/Разбан** | Блокировка/разблокировка пользователя (при бане — деактивация VPN) |

### 9.2. Уведомления админу

Админы получают уведомления:
- **О покупке:** `"💰 Новая покупка! Пользователь: ID 123456789 (@username) | Сумма: 200₽ | Тариф: 30 дней"`
- **Об ошибках** (в логах): неудачные активации, ошибки API, рассинхронизация

### 9.3. Детали ключевых команд

#### `/sync_users`

Сравнивает пользователей БД (с активными подписками) с пользователями Marzban. Восстанавливает отсутствующих.

```
📊 В БД активных: 15
📊 В Marzban: 13
✅ Восстановлено: 2
⏭️ Уже были: 13
❌ Ошибок: 0
```

#### `/check_hysteria`

Проверяет:
- Доступность API (количество клиентов)
- Содержимое `users.txt` (количество записей)
- Статус Docker-контейнера

```
🔍 Статус Hysteria2

✅ API доступен (15 клиентов)
📄 В users.txt: 15 пользователей
🌐 Сервер: your-domain.com:443
🐳 Docker: running
```

---

## 10. Отладка и мониторинг

### 10.1. Логи

```bash
# Все логи бота
docker compose logs -f bot

# Последние 100 строк
docker compose logs bot --tail 100

# Логи PostgreSQL
docker compose logs -f postgres

# Логи Hysteria2
docker logs hysteria2 -f

# Файловые логи (внутри контейнера → на хосте ./logs/)
tail -f logs/bot.log
tail -f logs/suspicious.log
```

**Уровни логирования** (настраиваются через `LOG_LEVEL`):
- `DEBUG` — подробная отладочная информация
- `INFO` — основные операции (рекомендуется для production)
- `WARNING` — предупреждения (fallback'и, retry)
- `ERROR` — ошибки (неудачные API-вызовы, исключения)

### 10.2. Проверка статуса Hysteria2

```bash
# Через Telegram (команда админа)
/check_hysteria

# Вручную через API
curl http://127.0.0.1:25590/login -X POST \
  -H "Content-Type: application/json" \
  -d '{"password":"<your_api_password>"}'

# Список клиентов
curl -b "auth=TOKEN" http://127.0.0.1:25590/api/clients

# Статистика трафика
curl -b "auth=TOKEN" http://127.0.0.1:25590/api/traffic

# Статус Docker-контейнера
docker inspect hysteria2 --format '{{.State.Status}}'
docker logs hysteria2 --tail 50
```

### 10.3. Тестирование webhook

**Тестовый webhook через curl:**

```bash
# Имитация payment.succeeded от ЮKassa
curl -X POST https://your-domain.com:8443/webhook/yookassa \
  -H "Content-Type: application/json" \
  -H "X-Real-IP: 185.71.76.1" \
  -d '{
    "event": "payment.succeeded",
    "object": {
      "id": "2b50c450-000f-5000-9000-000000000001"
    }
  }'
```

> ⚠️ Webhook проверяет IP-адрес отправителя. Для тестирования с localhost используйте `X-Real-IP` с одним из разрешённых IP ЮKassa.

**Тестирование через ngrok (для разработки):**

```bash
# Запуск ngrok
ngrok http 8443

# Используйте URL из ngrok в настройках webhook ЮKassa
```

---

## 11. Часто задаваемые вопросы (FAQ)

### Почему Hysteria2 не подключается?

**Причины и решения:**

1. **Неверный пароль.** Убедитесь, что пароль в `hysteria2://` ссылке совпадает с паролем пользователя в `config.yaml` → `auth.userpass`.
   ```bash
   # Проверьте users.txt
   cat hysteria/users.txt
   ```

2. **Сертификат не установлен.** Проверьте наличие файлов:
   ```bash
   ls -la hysteria/certs/
   # Должны быть: fullchain.pem, privkey.pem
   ```

3. **Порт 443/UDP закрыт.** Откройте файрвол:
   ```bash
   sudo ufw allow 443/udp
   ```

4. **Контейнер не запущен:**
   ```bash
   docker ps | grep hysteria2
   docker logs hysteria2 --tail 20
   ```

5. **Неверный SNI.** Убедитесь, что `HYSTERIA_SNI` совпадает с доменом в сертификате.

### Почему в ссылке указан порт 8080, а не 443?

Это баг Marzban, который по умолчанию генерирует ссылки с внутренним портом панели. Бот исправляет это автоматически:

```python
# services/vpn_service.py
link = _re.sub(r":8080(?=[?&/#]|$)", ":443", link)
```

Если ссылка всё ещё содержит `8080`, проверьте настройки inbounds в Marzban.

### Что делать, если пользователь есть в БД, но его нет в Marzban?

Используйте команду `/sync_users` в админ-панели. Она:
1. Находит всех пользователей с активными подписками в БД
2. Сравнивает со списком пользователей в Marzban
3. Восстанавливает отсутствующих

### Как вручную синхронизировать пользователей?

```
/sync_users
```

Или вручную через API Marzban:

```bash
# Список пользователей Marzban
curl -H "Authorization: Bearer TOKEN" http://127.0.0.1:8000/api/users

# Список пользователей БД
docker compose exec postgres psql -U vpn_bot -d vpn_bot \
  -c "SELECT telegram_id, marzban_username FROM users WHERE marzban_username IS NOT NULL;"
```

### Как обновить сертификаты?

```bash
# 1. Обновление Let's Encrypt
sudo certbot renew

# 2. Копирование новых сертификатов
sudo cp /etc/letsencrypt/live/your-domain.com/fullchain.pem hysteria/certs/
sudo cp /etc/letsencrypt/live/your-domain.com/privkey.pem hysteria/certs/

# 3. Перезапуск Hysteria2
docker restart hysteria2
```

### Как проверить, что webhook ЮKassa работает?

```bash
# 1. Проверка healthcheck
curl -k https://your-domain.com:8443/health

# 2. Проверка registered webhook'ов
curl -u "<your_shop_id>:<your_secret_key>" \
  https://yookassa.ru/api/v3/webhooks

# 3. Логи бота
docker compose logs bot | grep "yookassa webhook"
```

### Как восстановить потерянные ключи?

Пользователь может получить ключи заново, нажав «🔑 Мой ключ» в боте. Ключи генерируются на основе данных из БД:
- VLESS-ссылка запрашивается из Marzban (`GET /api/user/{username}`)
- Hysteria2-ссылка формируется из `users.hysteria_password` + конфигурации сервера

---

## 12. Заключение и рекомендации

### 12.1. Лучшие практики для поддержки проекта

1. **Бэкапы.** Регулярно создавайте бэкапы PostgreSQL:
   ```bash
   docker compose exec postgres pg_dump -U vpn_bot vpn_bot > backup_$(date +%Y%m%d).sql
   ```

2. **Мониторинг.** Настройте мониторинг:
   - UptimeKuma или аналог для проверки healthcheck-эндпоинта
   - Alters для Docker-контейнеров (crash, restart)
   - Дисковое пространство для логов и БД

3. **Обновления.** Регулярно обновляйте:
   - `pip install --upgrade -r requirements.txt`
   - Docker-образы: `docker compose pull && docker compose up -d`
   - Сертификаты Let's Encrypt (автоматически через cron)

4. **Безопасность:**
   - Меняйте пароли PostgreSQL и API в production
   - Не раскрывайте API-пароли Hysteria2 (порт 25590 только localhost)
   - Используйте файрвол (ufw): откройте только 443/UDP, 443/TCP, 8443/TCP
   - Периодически проверяйте логи `suspicious.log`

5. **Структура кода.** При внесении изменений:
   - Handlers → только UI-логика
   - Services → бизнес-логика
   - Database → только CRUD
   - Тексты → `texts.py`

### 12.2. Возможные улучшения в будущем

1. **Адаптивная скорость Hysteria2.** Вместо фиксированного лимита `100 mbps` для всех — настраивать ACL через API для каждого пользователя.

2. **Кэширование.** Добавить Redis для кэширования:
   - Сессий аутентификации (Marzban JWT, Hysteria2)
   - Часто запрашиваемых данных (список inbounds)

3. **Rate limiting в БД.** Текущий RateLimitMiddleware работает в памяти (сбрасывается при перезапуске). Можно перенести в Redis или PostgreSQL.

4. **Аналитика.** Добавить дашборд с:
   - График выручки
   - Конверсия trial → paid
   - Топ тарифов
   - Отток пользователей

5. **Web-интерфейс.** Текущий FastAPI-сервер уже имеет auth API. Можно развить в полноценный личный кабинет с:
   - Управлением подпиской
   - Историей платежей
   - Сменой тарифа

6. **Автоматический renewal.** Обновление сертификатов Let's Encrypt уже настроено через cron, но стоит добавить проверку и автоматический restart Hysteria2 после обновления.

7. **Multi-сервер.** Поддержка нескольких серверов Marzban/Hysteria2 для балансировки нагрузки и географического распределения.

8. **Миграции.** Текущий подход (автоматические ALTER TABLE в `engine.py`) работает для простых случаев. Для сложных миграций стоит рассмотреть Alembic.

---

## 13. История изменений

| Дата | Изменение | Причина |
|------|-----------|---------|
| Июнь 2026 | Переход на PostgreSQL | Масштабируемость, надёжность (vs SQLite) |
| Июнь 2026 | Переход на индивидуальную аутентификацию Hysteria2 (`userpass`) | Общий ключ не позволял отключать отдельных пользователей, утечка ключа = компрометация всех |
| Июнь 2026 | Автоматический webhook от ЮKassa | Ранее требовалось ручное подтверждение оплаты ("Я оплатил") |
| Июнь 2026 | Исправление QR-кодов | QR-коды не генерировались из-за некорректной интеграции Pillow |
| Июнь 2026 | Замена ссылок (127.0.0.1:8080 → домен:443) | Marzban генерировал ссылки с внутренним IP и портом панели |
| Июнь 2026 | СинхRONИЗАЦИЯ БД ↔ Hysteria2/Marzban | Пользователи могли оставаться активными после истечения подписки |
| Июнь 2026 | Добавление dummy `_disabled` пользователя | Hysteria2 падал при пустом `userpass` |
| Июнь 2026 | Приоритет БД: проверка `has_other_active_subscription` при деактивации | Trial мог убить активную платную подписку |

---

## 14. Известные проблемы

### 14.1. Перезапуск Hysteria2 при каждом добавлении/удалении пользователя

**Проблема:** `HysteriaUserManager.add_user()` и `remove_user()` вызывают `docker restart hysteria2`. Это прерывает все активные QUIC-сессии.

**Влияние:** Кратковременная потеря связи (1-3 секунды) для ВСЕХ пользователей Hysteria2 при добавлении/удалении любого пользователя.

**Предлагаемое решение:** Использовать API Hysteria2 для управления клиентами ( endpoints `POST /api/clients`, `DELETE /api/clients/{id}`), что не требует перезапуска. Текущий подход через `config.yaml` используется как fallback, если API недоступен.

### 14.2. Hysteria2 API vs config.yaml

**Проблема:** Существуют два механизма управления пользователями Hysteria2:
1. REST API (`hysteria/client.py`) — управление через HTTP API
2. `config.yaml` (`hysteria/user_manager.py`) — управление через файл конфигурации + restart

В текущей реализации активация подписки использует `HysteriaUserManager` (config.yaml), а не API-клиент.

**Предлагаемое решение:** Унифицировать подход: использовать REST API как основной механизм, а `HysteriaUserManager` — как fallback. Это устранит необходимость перезапуска контейнера.

### 14.3. Хранение паролей в открытом виде

**Проблема:** `hysteria_password` хранится в БД в открытом виде (не захешированный). Это необходимо для формирования `hysteria2://` ссылки, но создаёт риск при компрометации БД.

**Предлагаемое решение:** Шифрование паролей на уровне приложения (AES) с ключом в переменных окружения.

### 14.4. In-memory хранение link codes

**Проблема:** Коды привязки Telegram ↔ сайт (`_link_codes` в `webhook/server.py`) хранятся в памяти. При перезапуске бота все активные коды теряются.

**Предлагаемое решение:** Хранить коды в Redis или в БД (таблица `link_codes`).

### 14.5. Отсутствие health check для Hysteria2

**Проблема:** Docker Compose для Hysteria2 не имеет health check. Docker не знает, работает ли сервер корректно.

**Предлагаемое решение:** Добавить health check:
```yaml
healthcheck:
  test: ["CMD", "wget", "--spider", "-q", "http://127.0.0.1:25590"]
  interval: 30s
  timeout: 5s
  retries: 3