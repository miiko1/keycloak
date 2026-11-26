# Keycloak with Docker Compose

A Docker Compose deployment of [Keycloak](https://www.keycloak.org/) backed by PostgreSQL. It is configured for HTTP behind a reverse proxy, with `auth.miikonet.net` as the public hostname and `keycloak.miikonet.net` as the administration hostname.

This repository contains deployment configuration only; it does not build a custom Keycloak image or provide realm configuration, backup automation, or high availability.

## Contents

- [Architecture](#architecture)
- [Requirements](#requirements)
- [Configuration](#configuration)
- [Quick start](#quick-start)
- [Verify the deployment](#verify-the-deployment)
- [Reverse proxy](#reverse-proxy)
- [Routine operations](#routine-operations)
- [Persistent data and upgrades](#persistent-data-and-upgrades)
- [Production review](#production-review)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [Support](#support)
- [References](#references)
- [License](#license)

## Architecture

The `compose.yaml` file defines two services on a private bridge network:

| Service | Image | Purpose | Host port |
| --- | --- | --- | --- |
| `keycloak` | `quay.io/keycloak/keycloak:latest` | Identity and access management | `16480` → container `8080` |
| `postgres` | `postgres:17` | Keycloak database | `5432` → container `5432` |

PostgreSQL stores its data in the `postgres_data` named volume. Keycloak waits for the PostgreSQL health check before starting and uses the `public` schema in the `keycloak` database.

Both host ports bind to all interfaces by default. Use host firewall rules and a reverse proxy to control access; see [Production review](#production-review).

## Requirements

- A Linux host with Docker Engine and the Docker Compose v2 plugin
- Network access to Docker Hub and `quay.io`
- A reverse proxy capable of terminating TLS and setting forwarded headers
- DNS records for `auth.miikonet.net` and `keycloak.miikonet.net`, if using the configured hostnames

Check the installed versions:

```bash
docker --version
docker compose version
```

## Configuration

Compose reads `POSTGRES_PASSWORD`, `admin`, and `adminpassword` from the shell environment or a `.env` file in the project directory.

| Variable | Used by | Purpose |
| --- | --- | --- |
| `POSTGRES_PASSWORD` | PostgreSQL and Keycloak | Password for the `keycloak` database user |
| `admin` | Keycloak | Username for the bootstrap administrator |
| `adminpassword` | Keycloak | Password for the bootstrap administrator |

The Compose file also fixes these deployment values:

| Setting | Value |
| --- | --- |
| Public URL | `https://auth.miikonet.net` |
| Administration URL | `https://keycloak.miikonet.net` |
| Database name and user | `keycloak` |
| Keycloak launch mode | `start` (production mode) |
| Proxy headers | `xforwarded` |
| Container HTTP | Enabled |

Keep `.env` private and out of version control. Do not commit real credentials, include them in issue reports, or publish the output of `docker compose config`, which contains resolved configuration.

## Quick start

The following steps start the stack with the existing hostnames and port mappings.

1. Clone the repository and enter its directory:

   ```bash
   git clone https://gitea.miikonet.net/miikonet/keycloak.git
   cd keycloak
   ```

2. Create a private `.env` file. Replace every placeholder before continuing:

   ```bash
   umask 077
   cat > .env <<'EOF'
   POSTGRES_PASSWORD=REPLACE_WITH_A_UNIQUE_DATABASE_PASSWORD
   admin=REPLACE_WITH_A_BOOTSTRAP_ADMIN_USERNAME
   adminpassword=REPLACE_WITH_A_UNIQUE_ADMIN_PASSWORD
   EOF
   ```

   Generate suitable random passwords with a trusted password manager or, for example, `openssl rand -base64 32`. Store recovery copies securely.

3. Validate the Compose model without printing resolved values:

   ```bash
   docker compose config --quiet
   ```

4. Pull the images and start the services:

   ```bash
   docker compose pull
   docker compose up -d
   ```

5. Continue with [Verify the deployment](#verify-the-deployment). Configure the reverse proxy before using the public HTTPS URLs.

Changing the bootstrap variables later is not a substitute for rotating an existing administrator's credentials. PostgreSQL initialization variables also primarily affect a new, empty data directory; they do not reprovision an existing database user.

## Verify the deployment

Inspect container status and published ports:

```bash
docker compose ps
```

Confirm that Keycloak responds on its local HTTP port:

```bash
curl --fail --silent --show-error http://127.0.0.1:16480/ > /dev/null
```

A successful command exits with status `0`. After configuring TLS and DNS, open `https://keycloak.miikonet.net/admin` and sign in with the bootstrap administrator credentials.

If startup fails, inspect recent logs without posting credentials or other sensitive values:

```bash
docker compose logs --tail=100 postgres keycloak
```

## Reverse proxy

Keycloak is configured to trust `X-Forwarded` headers and to serve plain HTTP inside the deployment. The reverse proxy must provide HTTPS to clients and forward requests for both configured hostnames to the Keycloak service on host port `16480`.

For each hostname, configure the proxy to:

- Preserve the original `Host` header.
- Set `X-Forwarded-Proto` to the client protocol, normally `https`.
- Set or append `X-Forwarded-For` according to the proxy's trusted-proxy policy.
- Support the request sizes and timeouts required by the Keycloak console and authentication flows.
- Route only from trusted proxies; do not expose the HTTP port directly to untrusted networks.

The public and administration hostnames have different trust requirements. Restrict access to the administration interface where practical, and review Keycloak's current [hostname](https://www.keycloak.org/server/hostname) and [reverse proxy](https://www.keycloak.org/server/reverseproxy) documentation before changing these settings.

## Routine operations

Start or stop the stack from the repository root:

```bash
# Start existing services.
docker compose up -d

# Follow service logs; press Ctrl+C to stop following.
docker compose logs --follow keycloak postgres

# Stop containers while preserving the database volume.
docker compose stop

# Remove containers and networks while preserving the database volume.
docker compose down
```

Do not routinely run `docker compose down -v`: it deletes the project's named volumes, including the PostgreSQL data volume.

## Persistent data and upgrades

The PostgreSQL volume contains the Keycloak database and must be included in a tested backup and restore procedure. Keep backups off the host where practical, protect them as sensitive data, and test restoration before relying on them.

Before an upgrade:

1. Back up the database and record the current image references and Compose configuration.
2. Review the Keycloak and PostgreSQL release and upgrade notes.
3. Replace `latest` with a reviewed Keycloak version or immutable digest so the deployed version is reproducible.
4. Test the upgrade and rollback procedure in a separate environment.
5. Apply the change deliberately and verify authentication, administration, logs, and database health afterward.

Do not point a different PostgreSQL major version at the existing data directory as an in-place upgrade. Use PostgreSQL's supported dump/restore or `pg_upgrade` process with a tested backup.

## Production review

The existing Compose file is a starting point, not a complete production-hardening or high-availability design. Before relying on it for production, address at least the following:

- Pin reviewed Keycloak and PostgreSQL images instead of using `latest` or a moving major tag.
- Move credentials from environment interpolation to an appropriate secret-management mechanism and establish a rotation procedure.
- Restrict or remove the published PostgreSQL port unless remote database access is explicitly required. The application already reaches PostgreSQL over the Compose network.
- Bind Keycloak's HTTP listener to localhost or another proxy-only interface when the reverse proxy runs on the same host.
- Protect the administration hostname with network controls and strong administrator authentication where appropriate.
- Review the disabled strict-hostname settings against Keycloak's current security guidance.
- Add and test resource limits, log rotation, monitoring, alerting, and a meaningful Keycloak readiness check.
- Configure host firewall rules, TLS, patching, image scanning, and security updates outside Compose.
- Define backup retention, disaster recovery, deployment rollback, and database migration procedures.

Do not assume that an unhealthy status alone causes plain Docker Compose to restart a container. Monitor service health externally and ensure operational recovery procedures are tested.

## Troubleshooting

| Symptom | Likely cause | Recovery |
| --- | --- | --- |
| `docker compose config` reports an unset or empty value | A required variable is absent from `.env` or the shell | Check the three names in [Configuration](#configuration), then validate again. Do not paste real values into a public report. |
| PostgreSQL becomes unhealthy | The database cannot start or credentials/data are inconsistent | Inspect `docker compose logs postgres`; verify the volume, credentials, disk space, and PostgreSQL version. |
| Keycloak waits for or cannot reach PostgreSQL | The database is not ready or its connection settings do not match | Check both services with `docker compose ps` and inspect their logs. Keep the configured service name `postgres` on the shared network. |
| Keycloak starts but redirects to an unexpected URL | The hostname or forwarded headers do not match the external request | Verify both configured hostnames, DNS, TLS, `Host`, and `X-Forwarded-*` headers at the proxy. |
| The administration console is unreachable | DNS, proxy routing, firewall rules, or administrator access controls are misconfigured | Test local HTTP first, then trace the HTTPS request through DNS and the reverse proxy. |
| Port `16480` or `5432` cannot be bound | Another host process is using the port | Identify the conflicting process before changing a mapping or stopping another service. |
| Credentials stop matching after `.env` changes | Existing database or administrator credentials were not reprovisioned | Rotate credentials through the application/database's supported procedure, then update deployment secrets and recreate affected services. |

When requesting help, include the relevant command, Docker and Compose versions, and redacted logs. Remove passwords, tokens, cookies, personal data, and sensitive resolved configuration.

## Contributing

Keep changes focused and update this README whenever deployment behavior changes. Follow the project's [documentation best practices](https://github.com/miiko1/Documentation-best-practices-for-GitHub-and-Gitea) and [Docker Compose best practices](https://github.com/miiko1/docker-compose-best-practices).

Before submitting a change:

1. Validate the resolved Compose model with `docker compose config --quiet`.
2. Test changed commands in a clean, clearly described environment.
3. Check startup, service status, logs, authentication, and rollback where applicable.
4. Preview Markdown rendering and verify links on Gitea and GitHub when both are used.
5. Confirm that no credentials, personal data, or sensitive host details are included.

## Support

Use [Gitea Issues](https://gitea.miikonet.net/miikonet/keycloak/issues) to report deployment or documentation problems and propose improvements. Do not attach secrets or unredacted production data.

For product behavior, consult the [Keycloak documentation](https://www.keycloak.org/documentation). Security issues in Keycloak itself should follow the upstream project's security-reporting process rather than a public issue in this deployment repository.

## References

### Project practices

- [Documentation best practices for GitHub and Gitea](https://github.com/miiko1/Documentation-best-practices-for-GitHub-and-Gitea)
- [Docker Compose best practices](https://github.com/miiko1/docker-compose-best-practices)

### Keycloak

- [Keycloak documentation](https://www.keycloak.org/documentation)
- [Hostname configuration](https://www.keycloak.org/server/hostname)
- [Reverse proxy configuration](https://www.keycloak.org/server/reverseproxy)
- [Database configuration](https://www.keycloak.org/server/db)
- [Keycloak container image on Quay.io](https://quay.io/repository/keycloak/keycloak)

### Docker Compose and PostgreSQL

- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Compose file reference](https://docs.docker.com/reference/compose-file/)
- [PostgreSQL 17 documentation](https://www.postgresql.org/docs/17/)

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).

