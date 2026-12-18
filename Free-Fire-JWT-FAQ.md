# Free Fire JWT Token Fetcher — FAQ

Answers to the most common searches about fetching a **Free Fire JWT token** with this project.

## How to fetch a Free Fire JWT token?

Use the **Free Fire JWT token fetcher** endpoint with your guest account UID and password:

```
GET /v1/auth/{apikey}?uid={uid}&password={password}
```

The response contains the JWT (`token`), `accountId`, nickname, region and `serverUrl`. Try the live demo at https://jwt.tsunstudio.me/ or run it yourself — see **[Getting Started](Getting-Started)**.

## How to convert a Garena access token to Free Fire JWT?

```
GET /v1/auth/{apikey}?access_token={access_token}
```

No UID/password needed. The API inspects the access token, then completes the **MajorLogin** flow to return the JWT.

## What is Free Fire MajorLogin?

**MajorLogin** is Garena's login endpoint that exchanges an OAuth access token for the in-game **JWT session token**. The flow is: guest token grant → live version lookup → AES-encrypted Protobuf payload → `POST {server_url}/MajorLogin` → JWT. Full breakdown: **[How It Works](How-It-Works)**.

## Does the Free Fire JWT generator work on OB56?

Yes. The client version, release version (**OB56**) and MajorLogin server are discovered live from the game's version endpoint on every request, so game updates are picked up automatically in most cases.

## Free Fire JWT API — what endpoints are available?

| Endpoint | Purpose |
|----------|---------|
| `GET /v1/auth/{apikey}` | Fetch JWT via UID+password or access token |
| `GET /token` | Same, API key via `X-API-Key` header |
| `GET /api/get_jwt` | Compatibility endpoint (`guest_uid` + `guest_password`) |
| `POST /v1/admin/create-key` | Create time-limited API keys |

See **[API Reference](API-Reference)** and **[Admin API](Admin-API)**.

## Is this Free Fire JWT fetcher free and open source?

Yes — MIT licensed, by [TSun FreeFire](https://github.com/TSun-FreeFire). Repository: https://github.com/TSun-FreeFire/TSun-FF-JWT-API

## Why does MajorLogin return an invalid response?

Usually a game update changed something, or the login host moved to a new domain (the allowlist rejects unknown hosts on purpose). See **[Troubleshooting & FAQ](Troubleshooting)**.
