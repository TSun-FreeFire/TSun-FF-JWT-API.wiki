# API Reference

Base URL (local): `http://127.0.0.1:5000`

All responses are JSON.

---

## `GET /`

Serves the built-in dashboard (OB56). No authentication. Useful for manual token generation in the browser.

---

## `GET /v1/auth/{apikey}`

Generates a Free Fire account **JWT token** from guest credentials **or** an existing Garena access token.

### Path parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `apikey` | string | Your API key. Either the master `VALID_API_KEY` or an active key from the database. |

### Query parameters

Provide **either** `uid` + `password`, **or** `access_token` — not both.

| Parameter | Type | Required | Description |
|-----------|------||:--------:|-------------|
| `uid` | string | ✅* | Guest account UID (numeric). |
| `password` | string | ✅* | Guest account password. |
| `access_token` | string | ✅* | Existing Garena access token. |

### Example requests

```bash
curl "http://127.0.0.1:5000/v1/auth/YOUR_API_KEY?uid=12345678&password=YOUR_GUEST_PASSWORD"
curl "http://127.0.0.1:5000/v1/auth/YOUR_API_KEY?access_token=YOUR_ACCESS_TOKEN"
```

### Success — `200 OK`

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

### Response fields

| Field | Description |
|-------|-------------|
| `accountId` | Numeric Free Fire account ID. |
| `name` | Player nickname (falls back to `Player_<accountId>`). |
| `agoraEnvironment` | Voice/Agora environment, when provided upstream. |
| `ipRegion` / `lockRegion` / `notiRegion` | Account regions. |
| `serverUrl` | Game client backend URL for this account. |
| `accessToken` | Garena OAuth access token. |
| `token` | The **JWT** used to authenticate game requests. |
| `region` | Account region. |
| `status` | Account status, when provided upstream. |
| `uid` | Guest UID used for the login. |

Successful responses are cached in memory per credential set (`TOKEN_CACHE_TTL`, default 7 hours).

### Key validation logic

1. If `apikey == VALID_API_KEY` → accepted (master key).
2. Otherwise the key is looked up in the `api_keys` table:
   - Must exist, have `status = 'active'`, and not be past `expires_at`.

### Error responses

| Status | Body | Cause |
|:------:|------|-------|
| `400` | `{"error": "Missing uid/password or access_token."}` | Neither credential form supplied. |
| `400` | `{"error": "Provide access_token or uid/password, not both."}` | Both forms supplied. |
| `400` | `{"error": "Guest token grant failed"}` | Garena rejected the guest credentials. |
| `400` | `{"error": "Access token is invalid"}` | Garena rejected the access token. |
| `401` | `{"error": "Invalid API key."}` | Key not found in DB and not the master key. |
| `401` | `{"error": "API key has expired or is invalid."}` | Key is revoked or past expiry. |
| `500` | `{"error": "Database verification failed."}` | DB lookup raised an exception. |
| `502` | `{"error": "Upstream login response was invalid."}` | MajorLogin did not return a valid JWT on any platform. |
| `502` | `{"error": "Token generation failed."}` | Unexpected upstream failure. |
| `504` | `{"error": "Upstream service timed out."}` | Upstream request timed out. |

---

## `GET /token`

Same as `/v1/auth/{apikey}`, but the API key is sent in the **`X-API-Key` header** instead of the path. Query parameters and responses are identical.

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  "http://127.0.0.1:5000/token?uid=12345678&password=YOUR_GUEST_PASSWORD"
```

---

## `GET /api/get_jwt`

Compatibility endpoint. API key via **`X-API-Key` header**; guest credentials use `guest_uid` + `guest_password` (or `access_token`).

```bash
curl -H "X-API-Key: YOUR_API_KEY" \
  "http://127.0.0.1:5000/api/get_jwt?guest_uid=12345678&guest_password=YOUR_GUEST_PASSWORD"
```

Success — `200 OK`:

```json
{ "success": true, "BearerAuth": "eyJhbGciOiJIUzI1NiIsInN2ciI6IjEiLCJ0eXAiOiJ..." }
```

Errors use `{"success": false, "message": "..."}` (or `"error": "INVALID_TOKEN"` for a rejected access token).

---

## Admin endpoints

Key-management endpoints (`/v1/admin/...`) are documented separately on the **[Admin API & Key Management](Admin-API)** page.
