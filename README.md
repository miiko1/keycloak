# keycloak

[Keycloak](https://www.keycloak.org/) + Postgres — homelab SSO / OIDC provider at
**auth.miikonet.net** (and `keycloak.miikonet.net`), Caddy → `192.168.1.50:16480`. Deployed as a
Dockhand git stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `keycloak` | `quay.io/keycloak/keycloak:26.8.3` | pinned minor version; `start` (prod, not `start-dev`) |
| `postgres` | `postgres:19` | dedicated DB, exposed on host port 5432 |

## Ports

- `16480:8080` — Keycloak web UI / OIDC endpoints (public via `auth.miikonet.net`)
- `5432:5432` — Postgres (host-exposed; internal only in practice)

## Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `postgres_data` (named) | `/var/lib/postgresql` | Keycloak database |

## Environment

Stored in Dockhand's encrypted env store (no committed `.env`):

- `POSTGRES_PASSWORD` — shared by `postgres` and Keycloak (`KC_DB_PASSWORD`)
- `admin`, `adminpassword` — bootstrap admin (Keycloak 26 `KC_BOOTSTRAP_ADMIN_*`)

Keycloak settings fixed in compose: `KC_DB=postgres`, `KC_PROXY_HEADERS=xforwarded`,
`KC_HTTP_ENABLED=true`, `KC_HOSTNAME=https://auth.miikonet.net`, `KC_PROXY=edge`,
`KC_HOSTNAME_ADMIN=https://keycloak.miikonet.net` (non-strict hostname).

## Deploy

```bash
docker compose up -d
```

Or via Dockhand as a git stack. Keycloak waits for Postgres (`condition: service_healthy`).

## Healthcheck

Keycloak's probe is a raw-socket `GET /realms/master/.well-known/openid-configuration` expecting
HTTP 200 (interval 30s, start_period 90s). Postgres uses `pg_isready`.

## Operations & gotchas

- **Version pinning**: Keycloak is pinned to 26.8.3. Upgrades across minors need a DB backup
  first (`postgres_data`) — Keycloak migrates the schema on boot and won't roll back.
- **Reverse proxy**: `KC_PROXY=edge` + `KC_PROXY_HEADERS=xforwarded` — Caddy must keep forwarding
  `X-Forwarded-*`; don't terminate TLS twice.
- **Clients**: homelab SSO consumers (e.g. Outline OIDC, Trek) register clients under
  `auth.miikonet.net`; redirect URIs must match the Caddy-fronted HTTPS URLs.
- **Bootstrap admin**: `admin`/`adminpassword` env vars only apply on first boot with an empty DB;
  after that, rotate the password in the admin console and treat the env entries as stale.
- **Postgres exposure**: port 5432 on the host is a convenience, not a requirement — firewall it
  if the box becomes internet-facing.