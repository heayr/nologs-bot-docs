# Security Checklist — VPN Bot Refactoring

## ✅ Authentication & Access Control

- [x] **BanCheckMiddleware** — Blocked users cannot interact with the bot (checked on every message and callback)
- [x] **AdminCheckMiddleware** — Admin-only routes are protected by `_check_admin()` at the handler level
- [x] **JWT authentication** — REST API endpoints require `Authorization: Bearer <token>` header
- [x] **JWT secret key** — Stored in `WEB_API_TOKEN` env variable, not hardcoded in source
- [x] **Password hashing** — bcrypt with salt for site user passwords (never stored in plaintext)

## ✅ Rate Limiting & Flood Protection

- [x] **Global rate limiter** — 100 requests/second per user (silently drops excess)
- [x] **Message rate limiter** — 20 messages/minute per user (non-admin)
- [x] **Callback rate limiter** — 30 callbacks/minute per user (non-admin)
- [x] **Promo code rate limiter** — 10 attempts/hour per user (brute-force protection)
- [x] **Admin bypass** — Admins are exempt from all rate limits
- [x] **Silent drop** — Rate-limited requests are dropped without error messages (prevents attacker awareness)

## ✅ Webhook Security

- [x] **YooKassa IP verification** — Only requests from known YooKassa IP ranges are accepted
- [x] **IP range validation** — Verified against published YooKassa CIDR blocks
- [x] **Body validation** — Empty or malformed webhook bodies return 200 (idempotent)
- [x] **X-Real-IP / X-Forwarded-For** — Headers are checked in order for proxied requests

## ✅ Input Sanitization & Injection Prevention

- [x] **`sanitize_text()`** — Removes control characters, limits length, strips whitespace
- [x] **`sanitize_promo_code()`** — Only allows `[A-Za-z0-9_]`, max 32 chars, uppercased
- [x] **`sanitize_telegram_id()`** — Only allows positive integers within valid Telegram ID range
- [x] **`sanitize_username()`** — Only allows `[A-Za-z0-9_]`, max 32 chars, lowercased
- [x] **`sanitize_callback_data()`** — Only allows `[A-Za-z0-9_:]`, max 64 chars
- [x] **Parameterized SQL queries** — All database queries use SQLAlchemy ORM (no raw SQL)
- [x] **No shell commands** — No subprocess/shell execution from user input

## ✅ Rate Limiting for Promo Code Brute-Force

- [x] **Per-user promo attempt tracking** — TTL-based counter in memory
- [x] **Promo code validation** — Validates existence, active status, expiry, usage limits, and plan restriction
- [x] **Error messages don't reveal** — which field failed (generic messages for invalid/expired/exhausted)

## ✅ Logging & Monitoring

- [x] **Suspicious activity logger** — Dedicated `suspicious.log` file for anomalous events
- [x] **Event types tracked** — Flood attempts, captcha failures, promo brute-force, unauthorized access
- [x] **Admin notification threshold** — After 3 suspicious events in 5 minutes, logs a warning
- [x] **Admin log DB** — Suspicious events are also recorded in `admin_logs` table
- [x] **Structured log format** — `SUSPICIOUS | user_id=X | type=Y | count=Z | details`

## ✅ Data Protection

- [x] **No secrets in logs** — Bot tokens, API keys, and passwords are not logged
- [x] **`.env` in `.gitignore`** — Environment files are excluded from version control
- [x] **Hashed IPs** — IP addresses are hashed before logging (`hash_sensitive_data()`)
- [x] **No PII in error messages** — User data is not exposed in exception responses

## ✅ Architecture (SOLID/DRY/KISS)

- [x] **Single Responsibility** — Each service class has one responsibility:
  - `VPNService` — VPN user management (Marzban + Hysteria)
  - `PaymentService` — Payment creation and promo validation
  - `SubscriptionService` — Subscription lifecycle
  - `UserService` — User CRUD and ban operations
- [x] **Open/Closed** — Adding a new VPN protocol requires only adding a new method to VPNService
- [x] **DRY** — Repeated patterns (username generation, key message formatting) are in services
- [x] **KISS** — No over-engineering; services are stateless with static methods
- [x] **Magic numbers eliminated** — All constants in `constants.py`

## ✅ Race Condition Protection

- [x] **Idempotent activation** — `SubscriptionService.activate()` checks if transaction is already completed before re-activating
- [x] **Transaction status guard** — Prevents double-activation from webhook + button race condition
- [x] **UUID preservation** — Existing Marzban users are updated, not recreated (preserves UUID)

## ⚠️ Recommended Additional Measures

### Environment Hardening
- [ ] **Use a secrets manager** (e.g., HashiCorp Vault, AWS Secrets Manager) instead of `.env` in production
- [ ] **Rotate secrets regularly** — API keys, JWT secret, Marzban passwords
- [ ] **Use HTTPS only** — Ensure all external endpoints use TLS
- [ ] **Enable rate limiting at reverse proxy level** (nginx/caddy) as first line of defense

### Bot-Specific
- [ ] **Captcha verification** — Add a simple math captcha for new users (prevents bot networks)
- [ ] **Telegram webhook secret token** — If using webhook mode, verify `X-Telegram-Bot-Api-Secret-Token`
- [ ] **Flood wait handling** — Implement exponential backoff when Telegram returns `429 Flood control`
- [ ] **Connection pooling** — Configure SQLAlchemy connection pool limits for production

### Monitoring
- [ ] **Alerting** — Set up alerts for: 5+ suspicious events/min, failed DB connections, Marzban API errors
- [ ] **Health check endpoint** — Already implemented at `/health`; consider adding to monitoring
- [ ] **Request metrics** — Consider adding Prometheus metrics for request rates and error rates

### Docker Security
- [ ] **Run as non-root** — Add `USER nonroot` to Dockerfile
- [ ] **Read-only filesystem** — Mount volumes as read-only where possible
- [ ] **Resource limits** — Add `memory` and `cpus` limits to docker-compose services
- [ ] **Network isolation** — Use Docker networks to isolate bot from Marzban/Hysteria APIs

### Database
- [ ] **Connection pooling** — Configure `pool_size` and `max_overflow` for production
- [ ] **Backup strategy** — Automated daily backups with rotation
- [ ] **Encryption at rest** — Enable PostgreSQL `pgcrypto` for sensitive columns

## 🔄 Security Middleware Chain (Order of Execution)

```
Incoming Request
    │
    ▼
┌─────────────────────────┐
│  1. RateLimitMiddleware  │  ← Cheapest check, prevents resource exhaustion
│     (per-user counter)   │
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│  2. BanCheckMiddleware   │  ← Blocks banned users immediately
│     (DB lookup)          │
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│  3. Handler Logic        │  ← Business logic + service calls
│     (input sanitization) │
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│  4. Service Layer        │  ← VPN, Payment, Subscription services
│     (validation + API)   │
└─────────────────────────┘
    │
    ▼
┌─────────────────────────┐
│  5. Database Layer       │  ← SQLAlchemy ORM (parameterized queries)
│     (crud.py)            │
└─────────────────────────┘
```

## 🏗️ File Structure After Refactoring

```
telegram_bot_nologs/
├── main.py                    # Entry point with middleware registration
├── config.py                  # Configuration from env vars
├── constants.py               # All magic numbers/strings
├── exceptions.py              # Custom exception hierarchy
│
├── middleware/                 # Security middleware
│   ├── access_control.py      # BanCheck + AdminCheck
│   ├── rate_limit.py          # Rate limiting with TTLCache
│   └── suspicious_activity.py # Anomaly tracking
│
├── services/                  # Business logic layer
│   ├── vpn_service.py         # Marzban + Hysteria management
│   ├── payment_service.py     # YooKassa + promo validation
│   ├── subscription_service.py # Subscription lifecycle
│   └── user_service.py        # User CRUD + ban
│
├── handlers/                  # Telegram handlers (thin, delegate to services)
├── database/                  # ORM models + CRUD operations
├── keyboards/                 # Inline/Reply keyboards
├── utils/
│   ├── security.py            # Input sanitization + hashing
│   ├── formatters.py          # Text formatting
│   └── qr_generator.py       # QR code generation
├── webhook/                   # FastAPI server
├── scheduler/                 # APScheduler jobs
├── payments/                  # YooKassa integration
├── marzban/                   # Marzban API client
└── hysteria/                  # Hysteria 2 API client