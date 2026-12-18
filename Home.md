# Free Fire JWT Token Fetcher — TSun FF JWT API Wiki (OB56)

A lightweight **Flask API** that emulates the Free Fire / Garena guest-login handshake to return a valid account **JWT token** in real time. Current game build: **OB56** (client `1.135.4`).

It is built around **Protobuf** message encoding, **AES-CBC** request encryption, and a **live version lookup** that discovers the current client version, release version and MajorLogin server at request time — so game updates usually need no code change. Access is gated by an API-key layer backed by a **Neon PostgreSQL** database, and a small admin API lets you mint, list and revoke time-limited keys.

---

## ⚡ At a glance

| | |
|---|---|
| **Language** | Python 3.10+ (tested on 3.11/3.12) |
| **Framework** | Flask + Gunicorn (gevent workers) |
| **Transport** | [requests](https://requests.readthedocs.io/) — TLS verification on, redirects disabled |
| **Encoding** | Protocol Buffers (login payload built in code; `MajorLoginRes` / `GetLoginDataRes`) |
| **Crypto** | AES-128-CBC (PyCryptodome) |
| **Database** | Neon PostgreSQL (`psycopg2`) |
| **Frontend** | Built-in dashboard (`/`) with OB56 badge |
| **License** | MIT |

---

## 🧭 Documentation

| Page | What's inside |
|------|---------------|
| **[Getting Started](Getting-Started)** | Clone, install dependencies, run locally |
| **[Configuration](Configuration)** | Environment variables & optional overrides |
| **[API Reference](API-Reference)** | The `/v1/auth`, `/token` and `/api/get_jwt` endpoints |
| **[Admin API & Key Management](Admin-API)** | Create / list / revoke API keys |
| **[How It Works](How-It-Works)** | The full login handshake, step by step |
| **[Deployment](Deployment)** | Docker, Docker Compose, VPS + Nginx, Vercel |
| **[Troubleshooting & FAQ](Troubleshooting)** | Common errors and fixes |
| **[Free Fire JWT FAQ](Free-Fire-JWT-FAQ)** | Fetch JWT, access token to JWT, MajorLogin explained |

---

## 🚀 What it does

```
Client ──GET /v1/auth/{apikey}?uid=&password=──►  TSun FF JWT API
                                                       │
                                 1. Garena OAuth guest token grant (JSON)
                                 2. Live version lookup → release + server
                                 3. Build + AES-encrypt Protobuf login payload
                                 4. POST to MajorLogin (preferred platform first)
                                 5. Parse MajorLoginRes + nickname lookup
                                                       │
Client ◄──────────  JSON { accountId, token, ... } ◄──┘
```

A successful response looks like:

```json
{
  "accountId": "1234567897",
  "name": "PlayerName",
  "agoraEnvironment": null,
  "ipRegion": "PK",
  "lockRegion": "PK",
  "notiRegion": "PK",
  "serverUrl": "https://clientbp.ggpolarbear.com",
  "accessToken": "f9596a1377d3daf61a",
  "token": "eyJhbGciOiJIUzI1NiIsInN2ciI6IjEiLCJ0eXAiOiJ...",
  "region": "PK",
  "status": "N/A",
  "uid": "12345678"
}
```

You can also authenticate with an existing Garena `access_token` instead of `uid` + `password` — see **[API Reference](API-Reference)**.

---

## 🔒 Important notes

- This project is intended for **authorized, educational and research use** against accounts you own or are permitted to test.
- It relies on **guest UID + password** credentials and never stores them — credentials are used only for the live handshake, and server logs redact passwords and API keys.
- Login data and tokens are only sent to known Garena login domains over verified HTTPS. See **[How It Works](How-It-Works)**.
- Treat your `VALID_API_KEY`, `ADMIN_KEY` and `DATABASE_URL` as **secrets**. Never commit a real `.env` file. See **[Configuration](Configuration)**.

---

## 👥 Credits

Developed by [**𝙎ค૯𝙀𝘿✘🫀**](https://github.com/saeedx302) · Team [**TSun FreeFire**](https://github.com/TSun-FreeFire) × Script Kittens.

Released under the **MIT License**.
