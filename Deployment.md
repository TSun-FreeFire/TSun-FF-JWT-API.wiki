# Deployment

Four supported ways to run the API. All of them need the three environment variables from **[Configuration](Configuration)** (`VALID_API_KEY`, `ADMIN_KEY`, `DATABASE_URL`).

> Production runs under **Gunicorn** with **gevent** workers on port **8077** (see `gunicorn.conf.py`). Don't use the Flask debug server (`python app.py`) in production.

---

## Option 1 — Docker

The `Dockerfile` builds a slim Python 3.11 image and launches Gunicorn:

```bash
# Build
docker build -t tsun-ff-jwt-api .

# Run
docker run -d --name tsun-ff-jwt-api \
  -p 127.0.0.1:8077:8077 \
  -e VALID_API_KEY="..." \
  -e ADMIN_KEY="..." \
  -e DATABASE_URL="postgresql://..." \
  tsun-ff-jwt-api
```

The container exposes port **8077** and runs `gunicorn --config gunicorn.conf.py app:app`.

---

## Option 2 — Docker Compose

`docker-compose.yml` wires the same image with a restart policy and a health check. It reads the secrets from your shell / `.env`:

```bash
# Provide values via a .env file or exported variables, then:
docker compose up -d --build
```

Key points from the compose file:

- Published as `127.0.0.1:8077:8077` (bound to localhost — put a reverse proxy in front).
- `restart: always`.
- Health check hits `http://localhost:8077/` every 30s.
- Reads `VALID_API_KEY`, `ADMIN_KEY`, `DATABASE_URL` from the environment.

---

## Option 3 — VPS + Nginx + HTTPS (automated)

`setup-domain-in-vps.sh` is a one‑shot provisioning script for a fresh Ubuntu/Debian VPS. It:

1. Installs Nginx, Certbot and Docker.
2. Builds the image and starts the container (via Compose if available).
3. Writes an Nginx reverse‑proxy vhost to `127.0.0.1:8077`.
4. Obtains a Let's Encrypt certificate and enables HTTPS redirect.

### Usage

```bash
# Load your secrets first (the script also reads a local .env automatically)
export VALID_API_KEY="..."
export ADMIN_KEY="..."
export DATABASE_URL="postgresql://..."

# Optional overrides
export DOMAIN="jwt.example.com"
export EMAIL="admin@example.com"
export APP_PORT="8077"

chmod +x setup-domain-in-vps.sh
./setup-domain-in-vps.sh
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `DOMAIN` | `jwt.tsunstudio.pw` | Public domain for the vhost & cert. |
| `EMAIL` | `admin@tsunstudio.pw` | Email for Let's Encrypt. |
| `APP_PORT` | `8077` | Internal app port. |
| `PROJECT_DIR` | current dir | Project root. |
| `CONTAINER_NAME` / `IMAGE_NAME` | `tsun-ff-jwt-api` | Docker names. |

Point your domain's DNS **A record** at the VPS before running, so Certbot can validate.

---

## Option 4 — Vercel

`vercel.json` configures the `@vercel/python` builder to serve `app.py` for all routes:

```json
{
  "version": 2,
  "builds": [{ "src": "app.py", "use": "@vercel/python" }],
  "routes": [{ "src": "/(.*)", "dest": "app.py" }]
}
```

Set `VALID_API_KEY`, `ADMIN_KEY` and `DATABASE_URL` as **Environment Variables** in the Vercel project settings, then deploy. No version/login-host config is needed — discovery is automatic (OB56).

> ⚠️ Vercel's Python runtime is serverless. Each cold start re-runs startup (env validation + DB connection). A managed Postgres (Neon) with connection pooling is recommended.

---

## Health & ports summary

| Concern | Value |
|---------|-------|
| Dev port | `5000` (Flask debug) |
| Prod port | `8077` (Gunicorn) |
| Health check | `GET /` returns the dashboard HTML |
| Workers | `cpu_count * 2 + 1`, gevent class |
