# Configuration

The API is configured through **environment variables**. Only three are required; everything else has a working default for the current build (**OB56**).

## Environment variables (required)

These are read from the process environment (or a local `.env` file via `python-dotenv`). If any is missing, the app fails at startup with `Missing required environment variable(s): ...`.

| Variable | Required | Description |
|----------|:--------:|-------------|
| `VALID_API_KEY` | ✅ | The **master** API key. Never expires; accepted by `/v1/auth/{apikey}`. |
| `ADMIN_KEY` | ✅ | Secret used to authorize the admin endpoints (sent as the `X-Admin-Key` header). |
| `DATABASE_URL` | ✅ | PostgreSQL connection string (Neon or compatible). Used for the `api_keys` table. |

### Example `.env`

```dotenv
VALID_API_KEY=YOUR_API_KEY
ADMIN_KEY=YOUR_ADMIN_KEY
DATABASE_URL=postgresql://user:password@host/dbname?sslmode=require
```

> 🔐 **Never commit your real `.env`.** It is git-ignored. Only `.env.example` (with placeholder values) belongs in the repository.

## Optional variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PORT` | `5000` | Port for `python app.py` (Gunicorn uses its own config). |
| `LOG_LEVEL` | `INFO` | Python logging level. |
| `BOOTSTRAP_VERSION` | `1.135.4` | Client version sent to the version endpoint. |
| `BOOTSTRAP_RELEASE` | `OB56` | Release sent to the version endpoint. The **live** release still comes from the version response. |
| `FALLBACK_VERSION_CODE` | `2019121503` | Client version code used if the version response omits it. |
| `VERSION_INFO_URL` | `https://version.ggwhitehawk.com/live/ver.php` | Version discovery endpoint. |
| `RELEASEVERSION` | *(unset)* | Explicit `ReleaseVersion` override. When unset, the live release from the version response is used. |
| `MAJOR_LOGIN_URL` | *(unset)* | Explicit MajorLogin base URL override. When unset, `server_url` from the version response is used (and allowlist-validated). Operator overrides must still be public HTTPS. |
| `ALLOWED_LOGIN_HOST_SUFFIXES` | `.ppmainecoonghj.com,.ggpolarbear.com,.freefiremobile.com` | Comma-separated host suffixes the version-chosen login server may use. Update if Garena moves login to a new domain. |
| `UPSTREAM_CA_BUNDLE` | *(unset)* | Path to a CA bundle for upstream TLS. Verification stays on; this only changes which CA is trusted. |
| `TOKEN_GRANT_URL` | `https://100067.connect.garena.com/api/v2/oauth/guest/token:grant` | Guest token grant endpoint. |
| `TOKEN_INSPECT_URL` | `https://100067.connect.garena.com/oauth/token/inspect` | Access-token inspect endpoint. |
| `CLIENT_SECRET` | built-in | Garena OAuth client secret override. |
| `MAIN_KEY_B64` / `MAIN_IV_B64` | built-in | Base64 AES key / IV overrides for the login payload. |
| `USERAGENT` | UnityPlayer UA | User-Agent sent to upstream servers. |
| `UPSTREAM_TIMEOUT` | `30` | Per-request upstream timeout, in seconds. |
| `TOKEN_CACHE_TTL` | `25200` | Seconds a successful token response is cached in memory. |
| `TOKEN_CACHE_ENABLED` | `1` | Set to `0`/`false`/`no` to disable the token cache. |
| `CONFIG_URL` | *(unset)* | Optional remote JSON config, see below. |

## Optional remote config

If `CONFIG_URL` is set, the app fetches a small JSON document at startup and applies these overrides:

```json
{
  "RELEASEVERSION": "OB56",
  "MAJOR_LOGIN_URL": "https://<free-fire-login-host>"
}
```

Both keys are optional. This is **not required** anymore — without it, the release version and login server are discovered live from the version endpoint on every request. See **[How It Works](How-It-Works)**.

## Where each value is used

- `VALID_API_KEY` / database keys → checked in **[API Reference](API-Reference)**.
- `ADMIN_KEY` → checked in **[Admin API](Admin-API)**.
- `DATABASE_URL` → the `api_keys` table, see **[Admin API](Admin-API)**.
- Bootstrap/version/allowlist values → the handshake, see **[How It Works](How-It-Works)**.
