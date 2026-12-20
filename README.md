# keycloak

[Keycloak](https://www.keycloak.org/) + Postgres — homelab SSO / OIDC provider at
**auth.miikonet.net** (and `keycloak.miikonet.net`), Caddy → `192.168.1.50:16480`. One login for
everything: consumers register OIDC clients here (Outline, Trek, …). Deployed as a Dockhand git
stack on the Docker host (192.168.1.50).

## Stack

| Service | Image | Notes |
| --- | --- | --- |
| `keycloak` | `quay.io/keycloak/keycloak:26.8.3` | pinned minor version; `start` (prod, not `start-dev`) |
| `postgres` | `postgres:19` | dedicated DB, exposed on host port 5432 |

## Architecture

```
Caddy (auth.miikonet.net / keycloak.miikonet.net) ──> 192.168.1.50:16480 ──> keycloak:8080
                                                                              └── postgres:5432 [keycloak_to_postgres net]
Postgres also published: 192.168.1.50:5432 (convenience/ops access)
```

Both services sit on the private `keycloak_to_postgres` bridge network. Keycloak starts only
after Postgres is healthy (`depends_on: condition: service_healthy`).

### Ports

- `16480:8080` — Keycloak web UI / OIDC endpoints (public via `auth.miikonet.net`)
- `5432:5432` — Postgres (host-exposed; internal only in practice)

### Volumes

| Volume | Mount | Notes |
| --- | --- | --- |
| `postgres_data` (named) | `/var/lib/postgresql` | Keycloak database |

### Environment

Stored in Dockhand's encrypted env store (no committed `.env` — see `.env.example`):

- `POSTGRES_PASSWORD` — shared by `postgres` and Keycloak (`KC_DB_PASSWORD`)
- `admin`, `adminpassword` — bootstrap admin (Keycloak 26 `KC_BOOTSTRAP_ADMIN_*`)

Keycloak settings fixed in compose: `KC_DB=postgres`, `KC_PROXY_HEADERS=xforwarded`,
`KC_HTTP_ENABLED=true`, `KC_HOSTNAME=https://auth.miikonet.net`, `KC_PROXY=edge`,
`KC_HOSTNAME_ADMIN=https://keycloak.miikonet.net` (non-strict hostname). Postgres DB/user are
hardcoded (`keycloak`/`keycloak`).

## Prerequisites

- Docker Engine + Compose v2; ~1.5 GB RAM for Keycloak + Postgres.
- DNS + reverse proxy with TLS in front (`auth.<your-domain>`); Keycloak runs in `edge` proxy mode
  and needs correct `X-Forwarded-*` headers, or redirects/links come out as http.
- ~2 GB disk for the DB volume.

## Setup from scratch

### 1. Directory layout

```
keycloak/
├── compose.yaml      # the stack (committed)
└── .env              # POSTGRES_PASSWORD, admin, adminpassword — not committed
```

### 2. Configure `.env`

```bash
cp .env.example .env   # then set real values
```

| Variable | Purpose | Example | Generate with |
| --- | --- | --- | --- |
| `POSTGRES_PASSWORD` | Postgres + Keycloak DB password | 48 hex chars | `openssl rand -hex 24` |
| `admin` | bootstrap admin username | `admin` | — |
| `adminpassword` | bootstrap admin password | strong string | `openssl rand -base64 18` |

### 3. compose.yaml

```yaml
volumes:
  postgres_data:
    driver: local

services:
  postgres:
    image: postgres:19
    volumes:
      - postgres_data:/var/lib/postgresql
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: $POSTGRES_PASSWORD
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U keycloak"]
      interval: 10s
      timeout: 5s
      retries: 5
    ports:
      - "5432:5432"
    networks:
      - keycloak_to_postgres
    restart: unless-stopped

  keycloak: #https://www.keycloak.org/documentation
    image: quay.io/keycloak/keycloak:26.8.3
    command: start #or start-dev
    environment:
      KC_DB: postgres
      KC_DB_URL_HOST: postgres
      KC_DB_URL_DATABASE: keycloak
      KC_DB_PASSWORD: $POSTGRES_PASSWORD
      KC_DB_USERNAME: keycloak
      KC_DB_SCHEMA: public
      KC_BOOTSTRAP_ADMIN_USERNAME: $admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: $adminpassword
      KC_PROXY_HEADERS: xforwarded
      KC_HTTP_ENABLED: true
      KC_HOSTNAME: https://auth.miikonet.net
      KC_PROXY: edge
      KC_HOSTNAME_STRICT: false
      KC_HOSTNAME_STRICT_HTTPS: false
      KC_HOSTNAME_ADMIN: https://keycloak.miikonet.net
    ports:
      - "16480:8080"
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - keycloak_to_postgres
    healthcheck:
      test: ["CMD-SHELL", "exec 3<>/dev/tcp/127.0.0.1/8080 && printf 'GET /realms/master/.well-known/openid-configuration HTTP/1.0\\r\\n\\r\\n' >&3 && head -1 <&3 | grep -q ' 200 '"]
      interval: 30s
      timeout: 5s
      start_period: 90s
      retries: 3
    restart: unless-stopped

networks:
  keycloak_to_postgres:
    driver: bridge
```

### 4. Validate and start

```bash
docker compose config
docker compose up -d
docker compose logs -f keycloak   # first boot creates the schema; ~60-90s
```

## Usage

- **Admin console**: `https://auth.miikonet.net/admin` — log in with the bootstrap admin
  (`admin`/`adminpassword` on first boot; rotate after). Create realms, clients (OIDC), users,
  roles.
- **Register a consumer app** (e.g. Outline): Clients → Create client → set Valid redirect URIs
  to the app's callback (e.g. `https://docs.miikonet.net/auth/oidc.callback`), Credentials tab →
  service account / secret as needed.
- **OIDC discovery** (verified live):

```bash
curl -s https://auth.miikonet.net/realms/master/.well-known/openid-configuration
# issuer: https://auth.miikonet.net/realms/master
```

- **Get a token** (password grant, for testing a client):

```bash
curl -s -X POST https://auth.miikonet.net/realms/master/protocol/openid-connect/token \
  -d grant_type=password -d client_id=<client-id> -d client_secret=<secret> \
  -d username=<user> -d password=<pass>
```

- **Admin REST API** (verified: 401 without token). Easiest path: create a confidential client
  with a service account + `realm-management` roles in the UI, then:

```bash
TOK=$(curl -s -X POST https://auth.miikonet.net/realms/master/protocol/openid-connect/token \
  -d grant_type=client_credentials -d client_id=<client-id> -d client_secret=<secret> \
  | python3 -c 'import json,sys; print(json.load(sys.stdin)["access_token"])')
curl -s -H "Authorization: Bearer $TOK" https://auth.miikonet.net/admin/realms
```

- **Day-2 ops**:

```bash
docker compose stop && docker compose start
docker compose pull && docker compose up -d   # version-pinned: bump the tag deliberately
docker compose logs -f keycloak
```

## Healthchecks & troubleshooting

- **Probes**: Keycloak's is a raw-socket `GET /realms/master/.well-known/openid-configuration`
  expecting HTTP 200 (interval 30s, start_period 90s). Postgres uses `pg_isready`.
- **Wrong redirects / mixed content**: proxy must forward `X-Forwarded-Proto/Host` and
  `KC_PROXY=edge` must stay; don't terminate TLS twice.
- **Keycloak won't start**: check `docker compose logs postgres` — wrong `POSTGRES_PASSWORD`
  after first init (creds are baked into `postgres_data` at first boot).
- **Lost admin password**: reset it with the Keycloak CLI inside the container
  (`docker compose exec keycloak bash -c '/opt/keycloak/bin/kc.sh bootstrap-admin admin <newpass>'`
  re-creates the bootstrap admin if missing), or recreate the DB (loses all realms).
- **Postgres exposure**: port 5432 on the host is a convenience, not a requirement — firewall it
  if the box becomes internet-facing.

## Operations & gotchas

- **Version pinning**: Keycloak is pinned to 26.8.3. Upgrades across minors need a DB backup
  first (`postgres_data`) — Keycloak migrates the schema on boot and won't roll back.
- **Backups**: `docker compose exec -T postgres pg_dump -U keycloak keycloak > keycloak.dump`
  (plus the volume for belt-and-braces). Restore into a fresh `postgres_data`.
- **Bootstrap admin**: `admin`/`adminpassword` env vars only apply on first boot with an empty DB;
  after that, rotate the password in the admin console and treat the env entries as stale.
- **Clients**: homelab SSO consumers (e.g. Outline OIDC, Trek) register clients under
  `auth.miikonet.net`; redirect URIs must match the Caddy-fronted HTTPS URLs exactly.
- **Deploy here**: Dockhand git stack; creds live in the encrypted env store.