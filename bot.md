# Документация Telegram-бота

## Обзор

Telegram-бот построен на **aiogram 3.17** с использованием **FSM** (Finite State Machine) для многошаговых сценариев (ввод промокода, создание промокода, выдача ключа, рассылка, бан). Бот работает в режиме **long polling** и параллельно запускает **FastAPI** webhook-сервер.

## Команды бота

### Пользовательские команды

| Команда / Кнопка | Описание | Хендлер |
|---|---|---|
| `/start` | Приветствие. Регистрирует/обновляет пользователя. Если подписка активна — показывает статус. Если новый пользователь — создаёт приветственный промокод `WELCOME{id}` (скидка 50% + 30 дней). | `handlers/start.py::cmd_start` |
| `/help` | Справка с инлайн-кнопками к основным функциям. | `handlers/start.py::cmd_help` |
| 🔑 **Мой ключ** | Показывает VLESS и Hysteria2 ссылки для подключения. Генерирует QR-код. | `handlers/key.py::my_key` |
| 🛒 **Купить подписку** | Отображает список тарифов с ценами. | `handlers/subscription.py::show_plans` |
| 🔄 **Продлить** | То же что и «Купить подписку» — показывает тарифы. | `handlers/subscription.py::show_plans` |
| 🆓 **Тестовый доступ** | Активирует бесплатный тест: 6 часов / 5 GB. Один раз для каждого пользователя (админы — без ограничений). | `handlers/subscription.py::test_access_button` |
| 📖 **Как подключиться** | Инструкции по подключению для iOS, Android, Windows, macOS. | `handlers/info.py::how_to_connect` |
| `/link` | Привязка Telegram-аккаунта к аккаунту на сайте. Без аргументов — генерирует код для ввода на сайте. С аргументом `/link CODE` — привязывает аккаунт по коду с сайта. | `handlers/start.py::cmd_link` |
| 🎁 **Промокод** | Ввод промокода для получения скидки или бонусных дней. | `handlers/promo.py::promo_start` |

### Админские команды

| Команда / Кнопка | Описание | Хендлер |
|---|---|---|
| `/admin` | Открывает админ-панель (только для ID из `ADMIN_IDS`). | `handlers/admin.py::admin_panel` |
| 📊 **Статистика** | Показывает: количество пользователей, активных подписок, выручку за сегодня/месяц, трафик Marzban. | `handlers/admin.py::admin_stats` |
| 👥 **Пользователи** | Список первых 30 пользователей с Telegram ID, username, статусом бана и Marzban-именем. | `handlers/admin.py::admin_users` |
| 🔑 **Выдать ключ** | FSM: ввод Telegram ID → выбор тарифа → выдача подписки пользователю. Создаёт/продлевает пользователя в Marzban. | `handlers/admin.py::admin_grant_start` |
| 🎁 **Промокоды** | Меню управления промокодами: создание и просмотр списка. | `handlers/admin.py::admin_promos_menu` |
| 📢 **Рассылка** | FSM: ввод текста → предпросмотр → отправка всем пользователям с задержкой 50мс между сообщениями. | `handlers/admin.py::admin_mail_start` |
| 🚫 **Бан юзера** | FSM: ввод Telegram ID → бан/разбан (toggle). При бане — деактивирует VPN-подключение в Marzban. | `handlers/admin.py::admin_ban_start` |

## FSM-состояния

### Процесс выдачи ключа (AdminStates)

```mermaid
stateDiagram-v2
    [*] --> grant_user_id: admin_grant_start
    grant_user_id --> grant_plan: Telegram ID получен
    grant_plan --> [*]: План выбран → ключ выдан
    
    grant_user_id --> [*]: Ошибка → state.clear()
    grant_plan --> [*]: Ошибка → state.clear()
```

- `grant_user_id` — ожидание Telegram ID или @username
- `grant_plan` — выбор тарифа через inline-кнопки

### Процесс создания промокода (AdminStates)

```mermaid
stateDiagram-v2
    [*] --> promo_code
    promo_code --> promo_discount: Код принят
    promo_discount --> promo_free_days: Скидка принята
    promo_free_days --> promo_plan_days: Бесплатные дни приняты
    promo_plan_days --> promo_max_uses: Тариф принят
    promo_max_uses --> promo_expiry: Лимит использований принят
    promo_expiry --> [*]: Дата принята → промокод создан
    
    promo_code --> [*]: Ошибка
    promo_discount --> [*]: Ошибка
    promo_free_days --> [*]: Ошибка
    promo_plan_days --> [*]: Ошибка
    promo_max_uses --> [*]: Ошибка
    promo_expiry --> [*]: Ошибка
```

- `promo_code` — ввод кода промокода (только буквы и цифры)
- `promo_discount` — скидка в процентах (0-100)
- `promo_free_days` — количество бесплатных дней (0+)
- `promo_plan_days` — привязка к тарифу (30, 90, 365) или «любой»
- `promo_max_uses` — максимальное количество использований
- `promo_expiry` — дата истечения в формате ДД.ММ.ГГГГ или «нет»

### Процесс рассылки (AdminStates)

```mermaid
stateDiagram-v2
    [*] --> mail_text
    mail_text --> mail_confirm: Текст получен
    mail_confirm --> [*]: Отправка / Отмена
```

- `mail_text` — ввод текста рассылки
- `mail_confirm` — подтверждение через inline-кнопки

### Процесс бана (AdminStates)

```mermaid
stateDiagram-v2
    [*] --> ban_user_id
    ban_user_id --> [*]: ID получен → ban/unban
```

- `ban_user_id` — ввод Telegram ID для бана/разбана

### Ввод промокода пользователем (PromoStates)

```mermaid
stateDiagram-v2
    [*] --> waiting_for_code
    waiting_for_code --> [*]: Код принят / Ошибка
```

- `waiting_for_code` — ожидание ввода промокода

## Хендлеры и логика

### Middleware

Бот использует два middleware (в порядке выполнения):

1. **BanCheckMiddleware** — проверяет `is_banned` у пользователя. Если забанен — отвечает «🚫 Ваш аккаунт заблокирован» и блокирует обработку.
2. **RateLimitMiddleware** — TTL-кэш (1 секунда, 10000 записей) для защиты от спама. Повторные нажатия в течение 1 секунды игнорируются.

### start.py — Приветствие

- `/start`: Регистрирует пользователя (`create_or_update_user`). Если подписка активна — показывает дату окончания и оставшиеся дни. Если новый — показывает описание сервиса и отправляет приветственный промокод.
- `/help` и кнопка «ℹ️ Помощь»: Справочное сообщение с инлайн-кнопками.
- `/link`: Привязка Telegram к сайту (или наоборот). Генерирует одноразовый код (24 часа) или связывает аккаунт по коду.

### subscription.py — Покупка и активация

**Покупка подписки:**
1. Пользователь выбирает тариф → `plan_selected` показывает цену
2. Может ввести промокод → `promo_for_plan`
3. Нажимает «💳 Перейти к оплате» → `proceed_to_payment` создаёт платёж через ЮKassa
4. Пользователь оплачивает → нажимает «✅ Я оплатил» → `check_payment_callback` проверяет статус
5. При успехе → `_activate_subscription` создаёт/продлевает пользователя в Marzban + Hysteria 2
6. Отправляет сообщение с ключами

**Тестовый доступ:**
- Один раз для каждого пользователя (админы — без ограничений)
- Создаёт пользователя в Marzban с лимитом 5 GB и сроком 6 часов
- Помечает транзакцию и подписку как `is_trial=True`

**Активация подписки (`_activate_subscription`):**
- **Идемпотентность**: проверяет статус транзакции перед активацией
- **Marzban**: создаёт нового пользователя или продлевает существующего (максимальный из текущего и текущего времени + план)
- **Hysteria 2**: привязывает пароль аутентификации к пользователю
- **БД**: деактивирует старую подписку, создаёт новую, помечает транзакцию как completed

### key.py — Получение ключей

- «🔑 Мой ключ»: показывает VLESS и Hysteria2 ссылки
- VLESS ссылка получается из Marzban API (`get_user` → `links`), с исправлением порта 8080→443 и переименованием в NoLogs
- Hysteria2 ссылка генерируется локально по шаблону `hysteria2://password@host:port?sni=...#name`
- QR-код генерируется для VLESS ссылки

### promo.py — Промокоды

- Проверяет: активность, лимит использований, срок действия
- Сохраняет данные промокода в FSM-состояние для использования при покупке

### admin.py — Админ-панель

- Все функции проверяют `is_admin(user_id)` (сравнение с `ADMIN_IDS`)
- Логируются все действия через `add_admin_log`
- При бане — деактивирует VPN через установку `expire_timestamp` в прошлое

### info.py — Инструкции

- Содержит инструкции для 4 платформ (iOS, Android, Windows, macOS)
- Каждая платформа: список рекомендуемых приложений + пошаговая инструкция

## Env переменные бота

| Переменная | Описание | Пример |
|---|---|---|
| `BOT_TOKEN` | Токен Telegram бота | `<your_bot_token>` |
| `ADMIN_IDS` | Telegram ID администраторов через запятую | `123456,789012` |
| `MARZBAN_URL` | URL Marzban API (внутренний) | `http://127.0.0.1:8000` |
| `MARZBAN_SUBSCRIPTION_URL` | Публичный URL для ссылок подписок | `https://your-domain.com` |
| `MARZBAN_USERNAME` | Логин администратора Marzban | `admin` |
| `MARZBAN_PASSWORD` | Пароль администратора Marzban | `secret` |
| `HYSTERIA_API_URL` | URL Hysteria 2 API | `http://127.0.0.1:25590` |
| `HYSTERIA_API_PASSWORD` | Пароль API Hysteria 2 | `hex_string` |
| `HYSTERIA_AUTH_PASSWORD` | Пароль аутентификации клиентов | `hex_string` |
| `HYSTERIA_SERVER_HOST` | Домен Hysteria 2 сервера | `your-domain.com` |
| `HYSTERIA_SERVER_PORT` | Порт Hysteria 2 (по умолчанию 443) | `443` |
| `HYSTERIA_SNI` | TLS SNI для Hysteria 2 | `your-domain.com` |
| `HYSTERIA_INSECURE` | Пропуск проверки TLS-сертификата | `true` / `false` |
| `YOOKASSA_SHOP_ID` | Shop ID в ЮKassa | `<your_shop_id>` |
| `YOOKASSA_SECRET_KEY` | Secret Key ЮKassa | `test_...` / `live_...` |
| `YOOKASSA_TEST_MODE` | Тестовый режим ЮKassa | `True` / `False` |
| `https://your-domain.com/webhook/yookassa` | URL редиректа после оплаты | `https://t.me/...` |
| `WEBHOOK_HOST` | Публичный URL webhook'а ЮKassa | `https://your-domain.com/webhook/yookassa` |
| `WEBHOOK_PORT` | Порт FastAPI сервера | `8443` |
| `DATABASE_URL` | URL подключения к PostgreSQL | `postgresql+asyncpg://user:pass@host:5432/db` |
| `POSTGRES_DB` | Имя базы данных | `vpn_bot` |
| `POSTGRES_USER` | Пользователь PostgreSQL | `vpn_bot` |
| `POSTGRES_PASSWORD` | Пароль PostgreSQL | `<your_db_password>` |
| `TEST_TRAFFIC_LIMIT_GB` | Лимит трафика тестового доступа (GB) | `5` |
| `TEST_DURATION_HOURS` | Длительность тестового доступа (часы) | `6` |
| `PRICE_1D` | Цена 1 дня (₽) | `49` |
| `PRICE_30D` | Цена 30 дней (₽) | `299` |
| `PRICE_60D` | Цена 60 дней (₽) | `549` |
| `PRICE_90D` | Цена 90 дней (₽) | `749` |
| `PRICE_180D` | Цена 180 дней (₽) | `1299` |
| `PRICE_365D` | Цена 365 дней (₽) | `2199` |
| `ALLOWED_ORIGINS` | CORS origins для API | `https://your-domain.com` |
| `WEB_API_TOKEN` | Токен для legacy API авторизации | `<your_api_token>` |
| `LOG_LEVEL` | Уровень логирования | `INFO` / `DEBUG` |