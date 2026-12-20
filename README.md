# keycloak

Keycloak + Postgres — homelab SSO (auth.miikonet.net). Dockhand git stack.

- Ports: 16480 → 8080 (Keycloak), 5432 (Postgres)
- Data: named volume `postgres_data` → `/var/lib/postgresql/data`
- Env (Dockhand encrypted store): `POSTGRES_PASSWORD`, `admin`, `adminpassword`