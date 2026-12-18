# Troubleshooting & FAQ

## Startup errors

| Message | Cause | Fix |
|---------|-------|-----|
| `Missing required environment variable(s): ...` | `VALID_API_KEY`, `ADMIN_KEY` or `DATABASE_URL` not set. | Set them in `.env` / the environment. See **[Configuration](Configuration)**. |
| `Failed to load runtime configuration` | `CONFIG_URL` is set but the remote JSON couldn't be fetched/parsed. | Fix the URL, or unset `CONFIG_URL` — it is optional; version discovery is automatic. |
| `Failed to initialize the API-key database` | Bad `DATABASE_URL` or unreachable DB. | Verify the connection string, SSL mode, and that the DB is awake. |

## Request errors

| Status | Body | Meaning |
|:------:|------|---------|
| `400` | `Missing uid/password or access_token.` | Add `uid` + `password`, or `access_token`. |
| `400` | `Provide access_token or uid/password, not both.` | Send only one credential form. |
| `400` | `Guest token grant failed` | Garena rejected the guest UID/password (wrong credentials or banned account). |
| `400` | `Access token is invalid` | The supplied access token was rejected. |
| `401` | `Invalid API key.` | Key isn't the master key and isn't in the DB. |
| `401` | `API key has expired or is invalid.` | Key is `revoked` or past `expires_at`. |
| `401` | `Unauthorized admin access.` | Wrong/missing `X-Admin-Key` on an admin route. |
| `500` | `Database verification failed.` | DB lookup error during key check. |
| `502` | `Upstream login response was invalid.` | MajorLogin returned no valid JWT on any platform (see below). |
| `504` | `Upstream service timed out.` | Upstream was slow/unreachable; retry. |

## "Upstream login response was invalid" — what to check

1. **Game updated.** The release version and login server are discovered live, so this usually fixes itself. If Garena also changed the payload/AES values, the code needs an update.
2. **Login host moved.** If the version response points at a new domain, the allowlist rejects it on purpose. Add the new suffix to `ALLOWED_LOGIN_HOST_SUFFIXES` (see **[Configuration](Configuration)**) after confirming it is a real Garena domain.
3. **Account/platform issue.** The app already tries the account's preferred platform first, then platforms 1–9.
4. **Network/rate-limiting.** Check outbound HTTPS connectivity from the server and retry.

Server logs (INFO level) show the failing step. Guest passwords and API keys are redacted in logs.

## FAQ

**Q: Do I need a database just to test?**
Yes — `DATABASE_URL` is required at startup even if you only use the master key. Any PostgreSQL works; Neon is the default target.

**Q: How do I issue keys to other users?**
Use the admin API to mint 1/3/7/30-day keys. See **[Admin API](Admin-API)**.

**Q: Can I revoke the master key?**
Not via the API — it lives in the `VALID_API_KEY` env var. Rotate the variable and redeploy.

**Q: Where do the release version and login URL come from?**
They are discovered live from the game's version endpoint on every request (currently OB56). `RELEASEVERSION` / `MAJOR_LOGIN_URL` env vars or the optional remote config can override them. See **[How It Works](How-It-Works)**.

**Q: Do I need `template_gamedata.bin`?**
No. The login payload is built in code; the template file is no longer used at startup.

**Q: Is this safe to expose publicly?**
The auth endpoint accepts game credentials, so put it behind HTTPS and only hand out keys to trusted users. Never expose your `ADMIN_KEY`.

## Still stuck?

Open an issue on the [GitHub repository](https://github.com/TSun-FreeFire/TSun-FF-JWT-API/issues).
