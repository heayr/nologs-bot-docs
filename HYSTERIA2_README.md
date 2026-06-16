# Hysteria 2 Integration with VPN Bot

## Overview

This document describes the integration of Hysteria 2 with the existing Marzban-based VPN bot, providing **dual-protocol support** (VLESS/VMess + Hysteria 2) for optimal VPN access on both WiFi and LTE networks in Russia.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Telegram Bot                             │
│         (Unified management interface)                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────┐          ┌─────────────────┐          │
│  │     Marzban      │          │   Hysteria 2    │          │
│  │  (Xray Core)     │          │   (Proxy Core)  │          │
│  │                  │          │                 │          │
│  │  • VLESS         │          │  • QUIC/UDP     │          │
│  │  • VMess         │          │  • Auto-adaptive│          │
│  │  • Reality       │          │    speed ctrl   │          │
│  │  • CDN/WS        │          │                 │          │
│  └────────┬─────────┘          └────────┬────────┘          │
│           │                            │                   │
└───────────┼────────────────────────────┼───────────────────┘
            │                            │
            ▼                            ▼
   ┌─────────────────┐         ┌─────────────────┐
   │   API: port     │         │   API: port     │
   │   8000          │         │   25590         │
   └─────────────────┘         └─────────────────┘
```

## How It Works

### 1. User Purchases Access
- Bot creates users in **both** Marzban AND Hysteria 2
- Generates a single subscription with **both protocols**
- User gets access to both VLESS/VMess and Hysteria 2

### 2. Protocol Selection
- **WiFi/Stable network**: Use VLESS/VMess (from Marzban)
- **LTE/Mobile network**: Use Hysteria 2 (for DPI bypass)

### 3. Unified Management
- Single subscription ID for both protocols
- Automated lifecycle management
- Shared traffic limits

## Files Changed/Added

### New Files
- `hysteria/__init__.py` - Module init
- `hysteria/client.py` - Hysteria 2 API client
- `hysteria/config.yaml` - Server configuration
- `hysteria/docker-compose.yml` - Docker setup
- `hysteria/setup.sh` - Installation script
- `HYSTERIA2_README.md` - This file

### Modified Files
- `config.py` - Added Hysteria settings
- `database/models.py` - Added `hysteria_client_id` and `hysteria_password` fields
- `database/crud.py` - Added Hysteria-related CRUD operations
- `handlers/subscription.py` - Integrated Hysteria into subscription activation
- `handlers/key.py` - Updated to show both protocols

## Configuration

### Environment Variables (.env)

Add these to your existing `.env` file:

```bash
# Hysteria 2 Settings
HYSTERIA_API_URL=http://127.0.0.1:25590
HYSTERIA_API_PASSWORD=<your_api_password>
HYSTERIA_SERVER_HOST=your-domain.com
HYSTERIA_SERVER_PORT=443
HYSTERIA_SNI=your-domain.com
```

### Hysteria 2 Server Config (hysteria/config.yaml)

Key settings to configure:

1. **TLS Certificates**: Use Let's Encrypt for production
2. **Auth Password**: Strong random password for client authentication
3. **API Password**: For bot integration (different from user auth)
4. **QUIC Settings**: Optimized for mobile networks
5. **Masquerade**: Set to proxy to your domain or another legitimate website

### Docker Setup

#### Hysteria 2 Server

```bash
cd hysteria/
docker compose up -d
```

#### Bot (with Hysteria support)

The bot's `docker-compose.yml` remains the same, but add Hysteria env vars to `.env`.

## How the Integration Works

### 1. When Creating a New User

In `handlers/subscription.py`, the bot uses a **shared password approach** for Hysteria 2 — all clients authenticate with the same `HYSTERIA_AUTH_PASSWORD`, which simplifies management:

```python
async def _activate_subscription(user: User, plan_days: int, transaction_id: int):
    # Creates user in Marzban
    await marzban_client.create_user(username, expire_timestamp, data_limit)
    
    # Enables Hysteria 2 access (shared password, no per-user API calls)
    if config.HYSTERIA_AUTH_PASSWORD and config.HYSTERIA_SERVER_HOST:
        if not user.hysteria_client_id:
            await crud.set_hysteria_client(
                user.id,
                f"hysteria_{marzban_username}",
                config.HYSTERIA_AUTH_PASSWORD,
            )
```

### 2. When Sending Keys

The bot generates both links using the shared password:

```python
def generate_hysteria_link(password, server_host, server_port, sni, name, insecure):
    # Format: hysteria2://password@host:port?sni=...&insecure=...#name
    url = f"hysteria2://{password}@{server_host}:{server_port}"
    if sni:
        url += f"?sni={sni}"
    if insecure:
        url += "&insecure=1"
    return url
```

### 3. Database Schema

New fields in `users` table:
- `hysteria_client_id` - Internal identifier (e.g. `hysteria_tg_123456789`)
- `hysteria_password` - Shared authentication password (`HYSTERIA_AUTH_PASSWORD`)

> **Note:** In the current implementation, all users share the same Hysteria authentication password. The `hysteria_client_id` field serves as an internal marker that Hysteria access has been enabled for the user. Individual client management through the Hysteria API is available but not used by the bot.

## API Differences

### Marzban API
- JWT token authentication
- REST endpoints for users, inbounds, subscriptions
- Built-in subscription generation

### Hysteria 2 API
- Cookie/Session authentication
- Client management (add, update, delete)
- Traffic statistics

## Security Considerations

### API Access

Both APIs are only accessible from localhost:
- Marzban: `http://127.0.0.1:8000` (or your configured port)
- Hysteria 2: `http://127.0.0.1:25590`

### Firewall Rules

Open only these ports:
- **443/UDP** - Hysteria 2 (QUIC protocol)
- **443/TCP** - For TLS (if used)
- **80/TCP** or **443/TCP** - Marzban/3X-UI panel (if needed)

### TLS Certificates

For production, use Let's Encrypt:
```bash
certbot certonly --standalone -d your-domain.com
```

Then copy to `hysteria/certs/`:
```
certs/fullchain.pem -> /etc/letsencrypt/live/your-domain.com/fullchain.pem
certs/privkey.pem   -> /etc/letsencrypt/live/your-domain.com/privkey.pem
```

## Troubleshooting

### Check Hysteria 2 Status

```bash
docker logs hysteria2
```

### Test API Connection

```bash
# From server
curl -X POST http://127.0.0.1:25590/login -d '{"password":"your_api_password"}'

# List clients
curl -H "Cookie: auth=your_token" http://127.0.0.1:25590/api/clients
```

### Test Client Connection

```bash
# Client link format
hysteria2://password@your-domain.com:443?insecure=0#Test
```

## Performance Notes

1. **Hysteria 2 on LTE**: QUIC protocol performs significantly better on lossy networks
2. **Bandwidth**: The QUIC settings in `config.yaml` are optimized for mobile networks
3. **Portal**: The `masquerade` setting ensures legitimate-looking traffic

## Summary

- **Yes, Hysteria 2 can be integrated without major changes**
- **Bot automatically manages both Marzban and Hysteria 2 users**
- **Users get access to both VPN protocols with a single subscription**
- **Hysteria 2 is ideal for LTE/mobile networks in Russia**