# authentik-compose

Git-ops deployment of [authentik](https://goauthentik.io/) — an open-source identity provider — via Portainer with GitHub Actions automation and Traefik reverse proxy.

## Services

| Service | Image | Role |
|---------|-------|------|
| `server` | `ghcr.io/goauthentik/server` | Web UI & API |
| `worker` | `ghcr.io/goauthentik/server` | Background tasks |
| `postgresql` | `postgres:16-alpine` | Primary database |
| `redis` | `redis:7-alpine` | Session cache & messaging |

## Prerequisites

- Docker host with Portainer installed
- Traefik running in a Docker network (default: `traefik_default`)
- A GitHub repository for this project

## Quick Start

### 1. Generate secrets

```bash
# PostgreSQL password (max 99 chars)
openssl rand -base64 36 | tr -d '\n'

# authentik secret key (do NOT change after first install)
openssl rand -base64 60 | tr -d '\n'
```

### 2. Configure Portainer environment variables

Set these in Portainer stack environment (copy from `.env.example`):

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `PG_PASS` | ✅ | PostgreSQL password | _(generated)_ |
| `AUTHENTIK_SECRET_KEY` | ✅ | Cookie signing key — never change after install | _(generated)_ |
| `AUTHENTIK_HOST` | ✅ | Public hostname for Traefik routing | `auth.yourdomain.com` |
| `AUTHENTIK_IMAGE` | — | Server/worker image | `ghcr.io/goauthentik/server` |
| `AUTHENTIK_TAG` | — | Image tag | `2026.2.1` |
| `TRAEFIK_NETWORK_NAME` | — | Traefik Docker network | `traefik_default` |
| `TRAEFIK_CERTRESOLVER` | — | Traefik cert resolver name | `myresolver` |
| `PG_USER` | — | PostgreSQL username | `authentik` |
| `PG_DB` | — | PostgreSQL database name | `authentik` |
| `AUTHENTIK_LOG_LEVEL` | — | Log verbosity | `info` |
| `AUTHENTIK_EMAIL__HOST` | — | SMTP server | `smtp.yourdomain.com` |
| `AUTHENTIK_EMAIL__PORT` | — | SMTP port | `587` |
| `AUTHENTIK_EMAIL__USERNAME` | — | SMTP username | — |
| `AUTHENTIK_EMAIL__PASSWORD` | — | SMTP password | — |
| `AUTHENTIK_EMAIL__USE_TLS` | — | Enable STARTTLS | `true` |
| `AUTHENTIK_EMAIL__FROM` | — | Sender address | `authentik@yourdomain.com` |

### 3. Create Portainer stack

1. Portainer → **Stacks** → **Add stack**
2. **Build method**: Repository
3. **Repository URL**: `https://github.com/OWNER/authentik-compose`
4. **Branch**: `deploy` ← **important: not master**
5. **Compose path**: `docker-compose.yml`
6. Set all environment variables from step 2
7. Enable **GitOps updates** / auto-redeploy on webhook
8. Copy the webhook URL → add as GitHub secret `PORTAINER_REDEPLOY_HOOK`

### 4. Add GitHub secret

Settings → Secrets → Actions → **New repository secret**

| Name | Value |
|------|-------|
| `PORTAINER_REDEPLOY_HOOK` | Portainer stack webhook URL |

### 5. Deploy

Push to `master` or run the **Deploy Authentik Stack** workflow manually in the Actions tab.

### 6. Initial setup

Once running, visit: `https://auth.yourdomain.com/if/flow/initial-setup/`

This sets the `akadmin` admin credentials on first boot.

## GHCR Image Vendoring

The `vendor-images.yml` workflow mirrors `ghcr.io/goauthentik/server` to `ghcr.io/OWNER/authentik-vendor` weekly. This:

- Pins the exact image digest used in production
- Protects against upstream registry outages
- Logs digests to `vendor-digests.log` on the `deploy` branch

To use the vendored image, set in Portainer:
```
AUTHENTIK_IMAGE=ghcr.io/OWNER/authentik-vendor
AUTHENTIK_TAG=latest
```

Make the package visible: GitHub → Packages → `authentik-vendor` → Settings → visibility.

## How Updates Work

```
git push master
    → GitHub Actions: sync deploy branch
        → Portainer webhook triggered
            → Portainer pulls latest compose file
                → Redeploys stack
```

For authentik version upgrades: update `AUTHENTIK_TAG` in Portainer env vars (or run the vendor workflow for a new tag).

## Data Persistence

| What | Where |
|------|-------|
| PostgreSQL data | Named volume `authentik_db-data` |
| Redis data | Named volume `authentik_redis-data` |
| Media uploads | Bind mount `./media` |
| TLS certificates | Bind mount `./certs` |
| Custom templates | Bind mount `./custom-templates` |

## Links

- [authentik documentation](https://docs.goauthentik.io/)
- [Docker Compose install guide](https://docs.goauthentik.io/install-config/install/docker-compose/)
- [Configuration reference](https://docs.goauthentik.io/install-config/configuration/)
- [Release notes](https://docs.goauthentik.io/releases/)
