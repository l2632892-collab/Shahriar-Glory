# Shahriar Glory

A Python aiohttp web application.

## Deploy on Railway

1. Create a new Railway project and choose **Deploy from GitHub repo**.
2. Select `l2632892-collab/Shahriar-Glory`.
3. In **Variables**, set `ADMIN_PASSWORD` to a strong, private password.
4. Railway detects `railway.toml` and starts the app with `python app.py`.

The server binds to `0.0.0.0` and uses Railway's `PORT` environment variable.

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `ADMIN_PASSWORD` | Strongly recommended | Stable admin login password. If omitted, a temporary password is generated and printed to the service log on each start. |
| `PORT` | Supplied by Railway | HTTP listening port. |
| `LICENSE_ENFORCEMENT` | No | Set to `true` only if you intentionally want the legacy expiry guard enabled. Defaults to disabled for hosted deployments. |
| `LICENSE_SECRET` | Only for license signing | Private HMAC signing secret. Never commit it to Git. |

## Important security notes

- Do not store passwords, API tokens, account credentials, or runtime data in this public repository.
- Configure secrets in Railway **Variables**, not in source files.
- Runtime JSON data and team files are ignored by Git. Railway's local filesystem may be ephemeral; use a persistent volume if runtime data must survive redeployments.
- Any credentials previously committed to this public repository should be rotated.
