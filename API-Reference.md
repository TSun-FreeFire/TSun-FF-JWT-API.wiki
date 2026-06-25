# API Reference

Base URL (local): `http://127.0.0.1:5000`

All responses are JSON. Authentication is enforced per‑request via the API key in the path.

---

## `GET /`

Serves the static dashboard ("TSun Jwt Maker"). No authentication. Useful for manual token generation in the browser.

---

## `GET /v1/auth/{apikey}`

Generates a Free Fire account **JWT token** for the given guest credentials.

### Path parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `apikey` | string | Your API key. Either the master `VALID_API_KEY` or an active key from the database. |

### Query parameters

| Parameter | Type | Required | Description |
|-----------|------|:--------:|-------------|
| `uid` | string | ✅ | Guest account UID. |
| `password` | string | ✅ | Guest account password. |

### Example request

```bash
curl "http://127.0.0.1:5000/v1/auth/Your_Api_Key?uid=12345678&password=754NCUB3ZYJNAX1OI24B"
```

### Success — `200 OK`

```json
{
  "accountId": "1234567897",
  "agoraEnvironment": "live",
  "ipRegion": "PK",
  "lockRegion": "PK",
  "notiRegion": "SG",
  "serverUrl": "https://clientbp.ggpolarbear.com",
  "accessToken": "f9596a1377d3daf61a",
  "token": "eyJhbGciOiJIUzI1NiIsInN2ciI6IjEiLCJ0eXAiOiJ..."
}
```

### Response fields

| Field | Description |
|-------|-------------|
| `accountId` | Numeric Free Fire account ID. |
| `agoraEnvironment` | Voice/Agora environment (e.g. `live`). |
| `ipRegion` | Region inferred from the request IP. |
| `lockRegion` | Region the account is locked to. |
| `notiRegion` | Notification region. |
| `serverUrl` | Game client backend URL for this account. |
| `accessToken` | Garena OAuth access token obtained in step 1. |
| `token` | The **JWT** used to authenticate game requests. |

> The raw `ttl` and `anoUrl` fields from the upstream response are stripped before returning.

### Key validation logic

1. If `apikey == VALID_API_KEY` → accepted (master key).
2. Otherwise the key is looked up in the `api_keys` table:
   - Must exist, have `status = 'active'`, and not be past `expires_at`.

### Error responses

| Status | Body | Cause |
|:------:|------|-------|
| `400` | `{"error": "Missing uid or password."}` | `uid` or `password` query param absent. |
| `401` | `{"error": "Invalid API key. For purchase api key contact ..."}` | Key not found in DB and not the master key. |
| `401` | `{"error": "API key has expired or is invalid. ..."}` | Key is revoked or past expiry. |
| `500` | `{"error": "Database verification failed."}` | DB lookup raised an exception. |
| `500` | `{"error": "Token generation failed."}` | The upstream login handshake failed. |

---

## Admin endpoints

Key‑management endpoints (`/v1/admin/...`) are documented separately on the **[Admin API & Key Management](Admin-API)** page.
