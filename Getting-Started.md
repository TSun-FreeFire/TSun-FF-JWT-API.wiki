# Getting Started

This page walks you through running the API locally for development.

## Requirements

- **Python 3.10+** (3.11 recommended)
- A **Neon PostgreSQL** database (or any PostgreSQL connection string)
- `pip` / `venv`

## 1. Clone the repository

```bash
git clone https://github.com/TSun-FreeFire/TSun-FF-JWT-API.git
cd TSun-FF-JWT-API
```

## 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
# Linux / macOS
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

The dependencies are:

| Package | Purpose |
|---------|---------|
| `flask` | Web framework |
| `requests` | Upstream HTTP client (TLS verification on) |
| `protobuf>=6.30,<7` | Protocol Buffers runtime |
| `pytest` | Test suite (`tests/`) |
| `pycryptodome` | AES encryption |
| `gunicorn` + `gevent` | Production WSGI server |
| `python-dotenv` | Loads `.env` |
| `psycopg2-binary` | PostgreSQL driver |

## 4. Configure environment variables

Copy the example file and fill in your own values:

```bash
cp .env.example .env
```

```dotenv
# Master API Key (never expires, used by the frontend by default)
VALID_API_KEY=YOUR_API_KEY

# Admin Key (used to generate / revoke temporary API keys)
ADMIN_KEY=YOUR_ADMIN_KEY

# Neon PostgreSQL connection string
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
```

See **[Configuration](Configuration)** for the full list of optional variables.

## 5. Run the development server

```bash
python app.py
```

The app starts on **http://127.0.0.1:5000**. On startup it will:

1. Validate that `VALID_API_KEY`, `ADMIN_KEY` and `DATABASE_URL` are set.
2. Connect to PostgreSQL and create the `api_keys` table if it doesn't exist.
3. If `CONFIG_URL` is set, load the optional remote config overrides.

The game release version (**OB56**) and login server are discovered live per request, so there is nothing version-specific to configure. If a required variable or the database connection is missing, startup fails immediately.

## 6. Make your first request

```bash
curl "http://127.0.0.1:5000/v1/auth/YOUR_API_KEY?uid=12345678&password=YOUR_GUEST_PASSWORD"
```

Open **http://127.0.0.1:5000/** in a browser to use the built-in dashboard.

> For production, **do not** use `python app.py` (debug server). Use Gunicorn / Docker instead — see **[Deployment](Deployment)**.
