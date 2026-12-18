# How It Works

The API reproduces the same login handshake the Free Fire client performs against Garena, then returns the resulting session token as JSON. Current build: **OB56**, client `1.135.4`.

## High-level flow

```
                  ┌──────────────────────────────────────────────┐
  GET /v1/auth ──►│ 1. Validate API key (master key or DB lookup) │
                  └───────────────────────┬──────────────────────┘
                                          ▼
        ┌───────────────────────────────────────────────────────────┐
        │ 2. Garena OAuth guest token grant (JSON)                   │
        │    POST 100067.connect.garena.com/api/v2/oauth/            │
        │         guest/token:grant                                  │
        │    → data.access_token, data.open_id, platform             │
        └───────────────────────────┬───────────────────────────────┘
                                    ▼
        ┌───────────────────────────────────────────────────────────┐
        │ 3. Live version lookup                                     │
        │    GET version.ggwhitehawk.com/live/ver.php                │
        │    → client version, release (OB56), MajorLogin server     │
        │    server host validated against the login allowlist       │
        └───────────────────────────┬───────────────────────────────┘
                                    ▼
        ┌───────────────────────────────────────────────────────────┐
        │ 4. Build Protobuf login payload in code (platform field    │
        │    70 = account's preferred platform) → AES-128-CBC        │
        └───────────────────────────┬───────────────────────────────┘
                                    ▼
        ┌───────────────────────────────────────────────────────────┐
        │ 5. POST encrypted payload to {server_url}/MajorLogin       │
        │    preferred platform first, then platforms 1-9            │
        └───────────────────────────┬───────────────────────────────┘
                                    ▼
        ┌───────────────────────────────────────────────────────────┐
        │ 6. Parse MajorLoginRes → accountId, region, JWT, server    │
        │    URL; best-effort GetLoginData nickname lookup           │
        └───────────────────────────┬───────────────────────────────┘
                                    ▼
                            JSON response to client
```

## Step 1 — API-key validation

The incoming `apikey` is accepted if it equals the master `VALID_API_KEY`, or if it exists in the `api_keys` table with `status='active'` and an `expires_at` in the future. See **[API Reference](API-Reference)**.

## Step 2 — Garena OAuth guest token grant

A JSON `POST` is sent to:

```
https://100067.connect.garena.com/api/v2/oauth/guest/token:grant
```

with the guest `uid` (numeric) + `password`, `client_id`, `client_secret`, `response_type=token` and `client_type=2`. A successful response has `code: 0` and yields, under `data`:

- `access_token`
- `open_id`
- `uid`
- `main_active_platform` / `platform` — used as the preferred platform in step 5

If the caller supplies an `access_token` instead, the app calls `GET https://100067.connect.garena.com/oauth/token/inspect?token=...` and reads the same fields from `data`.

## Step 3 — Live version lookup

Before MajorLogin, the app asks the game's version endpoint which build is current:

```
GET https://version.ggwhitehawk.com/live/ver.php?version=1.135.4&release_version=OB56&...
```

The response provides `remote_version` (client version), `latest_release_version` (e.g. `OB56`), `client_version_code`, and `server_url` (the MajorLogin base URL). This is why game updates usually need **no code change** — the values are discovered per request. The bootstrap values sent in the query can be overridden with `BOOTSTRAP_VERSION` / `BOOTSTRAP_RELEASE`; see **[Configuration](Configuration)**.

### Login-host validation (SSRF protection)

Because `server_url` comes from a remote response, it is **validated before any login data is sent**:

- HTTPS only, no embedded credentials.
- Host must match the allowlist: `.ppmainecoonghj.com`, `.ggpolarbear.com`, `.freefiremobile.com` (configurable via `ALLOWED_LOGIN_HOST_SUFFIXES`).
- Private, loopback and link-local IPs, `localhost`, and `.local` hosts are rejected.
- The `location` URL returned by MajorLogin gets the same validation before the bearer token is sent to `GetLoginData`.
- All upstream requests disable redirects (`allow_redirects=False`), so a redirect cannot change the destination.
- Operator-set overrides (`MAJOR_LOGIN_URL` env var or remote config) skip the domain allowlist but must still be public HTTPS.

## Step 4 — Build & encrypt the login payload

The Protobuf login payload is **built in code** (wire format) — no template file is needed. Key fields include the current timestamp, client version, device profile, `open_id` (field 22), `access_token` (field 29), platform (field 70), client version code (field 83), and the current extra fields (94, 102, 108). The serialized payload is PKCS-padded and encrypted with **AES-128 in CBC mode** using `MAIN_KEY` / `MAIN_IV`.

## Step 5 — Call `MajorLogin`

The encrypted bytes are sent to `{server_url}/MajorLogin` with headers including:

| Header | Value |
|--------|-------|
| `User-Agent` | `UnityPlayer/2018.4.12f1 (UnityWebRequest/1.0, libcurl/8.5.0-DEV)` |
| `Content-Type` | `application/x-www-form-urlencoded` |
| `X-Unity-Version` | `2018.4.12f1` |
| `X-GA` | `v1 1` |
| `X-GA-SV` | current Unix time |
| `ReleaseVersion` | from the version lookup (e.g. `OB56`) |
| `Authorization` | `Bearer` |

The account's **preferred platform is tried first**; if it does not return a valid JWT, the remaining platforms 1–9 are tried in order.

## Step 6 — Parse the response

`MajorLoginRes` is parsed from the binary response (tolerating known transport prefixes). It provides `account_id`, `region`, the JWT `token`, and the account's game server `url`. A best-effort `GetLoginData` call then fetches the player nickname; if that fails, `name` falls back to `Player_<accountId>`. The final JSON shape is described in **[API Reference](API-Reference)**.

Successful responses are cached in memory per credential set for `TOKEN_CACHE_TTL` seconds (default 7 hours).

## Transport & TLS

Upstream calls use **requests** (run in a thread so the Flask handlers stay responsive), with **TLS certificate verification enabled** for every call — version lookup, MajorLogin, and GetLoginData. If an upstream ever needs a private CA, set `UPSTREAM_CA_BUNDLE` to a CA bundle path instead of disabling verification. Connection errors are retried once.

## Concurrency

Each request runs the handshake via `asyncio.run`, with blocking HTTP done in worker threads. In production, Gunicorn's **gevent** workers handle many concurrent connections — see **[Deployment](Deployment)**.
