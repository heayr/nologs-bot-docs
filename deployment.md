# Инструкция по деплою

## Обзор Docker Compose

Проект использует **два** Docker Compose файла:

1. **`docker-compose.yml`** (корень проекта) — PostgreSQL + Telegram Bot
2. **`hysteria/docker-compose.yml`** — Hysteria 2 VPN сервер

Marzban и YooKassa — внешние сервисы, управляются отдельно.

---

## Сервисы

### docker-compose.yml (основной)

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: always
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-vpn_bot}
      POSTGRES_USER: ${POSTGRES_USER:-vpn_bot}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-<your_db_password>}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-vpn_bot} -d ${POSTGRES_DB:-vpn_bot}"]
      interval: 10s
      timeout: 5s
      retries: 5

  bot:
    build: .
    restart: always
    network_mode: host
    env_file: .env
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  pgdata:
```

| Сервис | Образ | Режим сети | Порты | Описание |
|--------|-------|------------|-------|----------|
| `postgres` | `postgres:16-alpine` | bridge | `127.0.0.1:5432` | PostgreSQL — только localhost |
| `bot` | Сборка из `Dockerfile` | **host** | `WEBHOOK_PORT` (8443) | Telegram-бот + FastAPI webhook |

### hysteria/docker-compose.yml

```yaml
services:
  hysteria:
    image: tobyxdd/hysteria:v2
    container_name: hysteria2
    restart: always
    network_mode: host
    volumes:
      - ./config.yaml:/etc/hysteria/config.yaml:ro
      - ./certs:/etc/hysteria/certs:ro
    command: server -c /etc/hysteria/config.yaml
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

| Сервис | Образ | Режим сети | Порты | Описание |
|--------|-------|------------|-------|----------|
| `hysteria` | `tobyxdd/hysteria:v2` | **host** | `:443` (QUIC), `127.0.0.1:25590` (API) | Hysteria 2 VPN сервер |

---

## Переменные окружения

Все переменные определяются в файле `.env` в корне проекта.

### Telegram

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `BOT_TOKEN` | Токен от @BotFather | `<your_bot_token>` | ✅ |
| `ADMIN_IDS` | Telegram ID админов через запятую | `<your_telegram_id>` | ✅ |

### Marzban

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `MARZBAN_URL` | Внутренний URL API Marzban | `http://127.0.0.1:8000` | ✅ |
| `MARZBAN_SUBSCRIPTION_URL` | Публичный URL для подписок (HTTPS) | `https://your-domain.com` | ✅ |
| `MARZBAN_USERNAME` | Логин администратора Marzban | `admin` | ✅ |
| `MARZBAN_PASSWORD` | Пароль администратора Marzban | `secret` | ✅ |

### Hysteria 2

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `HYSTERIA_API_URL` | URL API Hysteria (localhost) | `http://127.0.0.1:25590` | Нет (по умолч. задан) |
| `HYSTERIA_API_PASSWORD` | Пароль API Hysteria | `a1b2c3d4......` | Нет |
| `HYSTERIA_AUTH_PASSWORD` | Пароль аутентификации клиентов | `a1b2c3d4......` | Нет |
| `HYSTERIA_SERVER_HOST` | Домен Hysteria сервера | `your-domain.com` | Нет |
| `HYSTERIA_SERVER_PORT` | Порт Hysteria (по умолч. 443) | `443` | Нет |
| `HYSTERIA_SNI` | TLS SNI | `your-domain.com` | Нет |
| `HYSTERIA_INSECURE` | Пропуск проверки сертификата | `true` | Нет |

### YooKassa

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `YOOKASSA_SHOP_ID` | Shop ID | `<your_shop_id>` | ✅ |
| `YOOKASSA_SECRET_KEY` | Secret Key | `<your_secret_key>` | ✅ |
| `YOOKASSA_TEST_MODE` | Тестовый режим | `True` / `False` | Нет (по умолч. True) |
| `https://your-domain.com/webhook/yookassa` | Редирект после оплаты | `https://your-domain.com` | Нет |

### Webhook / API сервер

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `WEBHOOK_HOST` | Публичный URL webhook'а | `https://your-domain.com/webhook/yookassa` | ✅ |
| `WEBHOOK_PORT` | Порт FastAPI (внутри контейнера) | `8443` | Нет (по умолч. 8000) |
| `ALLOWED_ORIGINS` | CORS origins | `https://your-domain.com` | Нет |
| `WEB_API_TOKEN` | Токен для legacy API | `<your_api_token>` | Нет |

### PostgreSQL

| Переменная | Описание | Пример | Обязательна |
|------------|----------|--------|-------------|
| `POSTGRES_DB` | Имя БД | `vpn_bot` | Нет (по умолч. vpn_bot) |
| `POSTGRES_USER` | Пользователь БД | `vpn_bot` | Нет (по умолч. vpn_bot) |
| `POSTGRES_PASSWORD` | Пароль БД | `<your_db_password>` | Нет (по умолч. <your_db_password>) |
| `DATABASE_URL` | URL подключения SQLAlchemy | `postgresql+asyncpg://user:pass@127.0.0.1:5432/db` | ✅ |

### Тарифы и тестовый доступ

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `TEST_TRAFFIC_LIMIT_GB` | Лимит трафика теста (GB) | `5` |
| `TEST_DURATION_HOURS` | Длительность теста (часы) | `6` |
| `PRICE_1D` | Цена 1 дня (₽) | `49` |
| `PRICE_30D` | Цена 30 дней (₽) | `299` |
| `PRICE_60D` | Цена 60 дней (₽) | `549` |
| `PRICE_90D` | Цена 90 дней (₽) | `749` |
| `PRICE_180D` | Цена 180 дней (₽) | `1299` |
| `PRICE_365D` | Цена 365 дней (₽) | `2199` |

### Прочее

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `LOG_LEVEL` | Уровень логирования | `INFO` |

---

## Сетевая топология контейнеров

```mermaid
graph LR
    subgraph "Docker: vpn-bot"
        PG[(PostgreSQL<br/>bridge: 5432)]
        BOT[Bot + FastAPI<br/>host: 8443]
    end

    subgraph "Docker: hysteria"
        HYST[Hysteria 2<br/>host: 443]
    end

    subgraph "Вне Docker"
        MARZ[Marzban<br/>:8000]
    end

    BOT -->|"SQL (localhost:5432)"| PG
    BOT -->|"HTTP (localhost:8000)"| MARZ
    BOT -->|"HTTP (localhost:25590)"| HYST
```

**Режим сети `host`**: контейнеры `bot` и `hysteria` используют сеть хоста напрямую (без port mapping). Это необходимо для:
- Бота: доступ к PostgreSQL и Marzban по `127.0.0.1`
- Hysteria: прямой доступ к порту `443` (QUIC не поддерживает Docker bridge NAT)

PostgreSQL работает в bridge-режиме с пробросом `127.0.0.1:5432:5432` для доступа из контейнера bot (через host network) и извне (для администрирования).

---

## Пошаговый деплой

### 1. Подготовка сервера

```bash
# Установить Docker и Docker Compose
curl -fsSL https://get.docker.com | sh
# Убедиться что docker compose v2 доступен
docker compose version
```

### 2. Клонирование и настройка

```bash
cd /opt
git clone https://github.com/your-username/nologs-bot-docs.git vpn-bot
cd vpn-bot

# Создать .env файл
nano .env
# Заполнить все переменные (см. таблицу выше)
```

### 3. Сертификаты для Hysteria 2

```bash
# Установить Certbot
apt install certbot

# Получить сертификат (Marzban уже должен слушать на 80 порту или временно остановить)
certbot certonly --standalone -d your-domain.com

# Скопировать сертификаты для Hysteria
mkdir -p hysteria/certs
cp /etc/letsencrypt/live/your-domain.com/fullchain.pem hysteria/certs/
cp /etc/letsencrypt/live/your-domain.com/privkey.pem hysteria/certs/
chmod 600 hysteria/certs/privkey.pem
```

### 4. Конфигурация Hysteria 2

Отредактировать `hysteria/config.yaml`:
- Заменить пароль `auth.password` и `api.password` на свои
- Проверить пути к сертификатам
- Убедиться что `masquerade` настроен корректно

### 5. Запуск

```bash
# Запустить Hysteria 2
cd hysteria
docker compose up -d
cd ..

# Запустить PostgreSQL и бота
docker compose up -d --build
```

### 6. Проверка

```bash
# Логи бота
docker compose logs -f bot

# Проверить health endpoint
curl http://localhost:8443/health

# Логи Hysteria
docker logs -f hysteria2
```

### 7. Автообновление сертификатов

```bash
# Добавить cron job для автообновления
echo "0 3 * * * certbot renew --deploy-hook 'cp /etc/letsencrypt/live/your-domain.com/fullchain.pem /opt/vpn-bot/hysteria/certs/ && cp /etc/letsencrypt/live/your-domain.com/privkey.pem /opt/vpn-bot/hysteria/certs/ && docker restart hysteria2'" | crontab -
```

---

## Добавление нового сервиса (будущий сайт)

Для добавления фронтенда на отдельном сервере:

### Вариант 1: Отдельный сервер (рекомендуется)

Фронтенд разворачивается на отдельном сервере и общается с ботом через REST API:

1. Фронтенд авторизует пользователя через `POST /api/auth/register` или `POST /api/auth/login`
2. Получает JWT-токен для последующих запросов
3. Показывает тарифы через `GET /api/prices`
4. Создаёт платежи через `POST /api/payment/create`
5. Показывает статус подписки через `GET /api/user/status`
6. Получает ключи через `GET /api/user/keys`

На основном сервере нужно:
- Настроить CORS (`ALLOWED_ORIGINS`) на домен фронтенда
- Убедиться что порт `WEBHOOK_PORT` доступен извне (через nginx/reverse proxy)

### Вариант 2: Тот же сервер (Docker)

Добавить в `docker-compose.yml`:

```yaml
services:
  # ... postgres, bot ...

  nginx:
    image: nginx:alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./frontend/dist:/usr/share/nginx/html:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    depends_on:
      - bot
```

Конфигурация nginx будет проксировать:
- `/api/*` и `/webhook/*` → `bot:8443` (или host network: `127.0.0.1:8443`)
- Остальное → статические файлы фронтенда

---

## Бэкап PostgreSQL

### Ручной бэкап

```bash
# Бэкап всей БД
docker exec postgres pg_dump -U vpn_bot vpn_bot > backup_$(date +%Y%m%d_%H%M%S).sql

# Бэкап только структуры
docker exec postgres pg_dump -U vpn_bot --schema-only vpn_bot > schema.sql

# Бэкап конкретных таблиц
docker exec postgres pg_dump -U vpn_bot -t users -t subscriptions vpn_bot > partial_backup.sql
```

### Автоматический бэкап (cron)

```bash
# Создать скрипт бэкапа
cat > /opt/vpn-bot/backup.sh << 'EOF'
#!/bin/bash
BACKUP_DIR="/opt/vpn-bot/backups"
mkdir -p "$BACKUP_DIR"
DATE=$(date +%Y%m%d_%H%M%S)
docker exec postgres pg_dump -U vpn_bot vpn_bot | gzip > "$BACKUP_DIR/backup_$DATE.sql.gz"
# Удалить бэкапы старше 30 дней
find "$BACKUP_DIR" -name "*.sql.gz" -mtime +30 -delete
EOF
chmod +x /opt/vpn-bot/backup.sh

# Добавить в cron (ежедневно в 3:00)
echo "0 3 * * * /opt/vpn-bot/backup.sh" | crontab -
```

### Восстановление из бэкапа

```bash
# Остановить бота (чтобы не писал в БД)
docker compose stop bot

# Восстановить
gunzip -c backup_20250115_030000.sql.gz | docker exec -i postgres psql -U vpn_bot vpn_bot

# Запустить бота
docker compose start bot
```

### Бэкап на внешнее хранилище (опционально)

```bash
# Добавить в cron: загрузка бэкапа на S3/Яндекс.Облако/etc
cat > /opt/vpn-bot/backup_upload.sh << 'EOF'
#!/bin/bash
/opt/vpn-bot/backup.sh
LATEST=$(ls -t /opt/vpn-bot/backups/backup_*.sql.gz | head -1)
# Пример для rclone (настроить remote заранее)
# rclone copy "$LATEST" remote:vpn-bot-backups/
EOF
chmod +x /opt/vpn-bot/backup_upload.sh
```

---

## Обновление

```bash
cd /opt/vpn-bot

# Получить последние изменения
git pull

# Пересобрать и перезапустить
docker compose up -d --build

# Проверить логи
docker compose logs -f bot
```

---

## Устранение проблем

### Бот не стартует

```bash
# Проверить логи
docker compose logs bot

# Частые причины:
# 1. Неверный BOT_TOKEN
# 2. PostgreSQL не доступен (проверить health)
# 3. Неверный DATABASE_URL
```

### PostgreSQL не отвечает

```bash
# Проверить статус
docker compose exec postgres pg_isready -U vpn_bot

# Перезапустить
docker compose restart postgres
```

### Hysteria 2 не работает

```bash
# Проверить логи
docker logs hysteria2

# Частые причины:
# 1. Сертификаты не найдены (проверить ./hysteria/certs/)
# 2. Порт 443 занят другим сервисом
# 3. Неверный пароль в config.yaml
```

### Webhook ЮKassa не приходит

```bash
# Проверить доступность порта
curl -I https://your-domain.com/webhook/yookassa

# Проверить reverse proxy (nginx, etc.)
# Убедиться что WEBHOOK_HOST указан верно
# Проверить белый список IP в yookassa.py