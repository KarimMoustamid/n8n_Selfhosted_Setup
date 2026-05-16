# n8n Self-Hosted

Self-hosted [n8n](https://n8n.io) workflow automation using Docker Compose with PostgreSQL as the database backend, accessible remotely via Tailscale.

## Services

| Service      | Image                     | Port  | Description                              |
|--------------|---------------------------|-------|------------------------------------------|
| `n8n`        | n8nio/n8n:latest          | 5678  | Workflow automation UI and API           |
| `postgres`   | postgres:16               | —     | Persistent database (internal)           |
| `tailscale`  | tailscale/tailscale:latest| —     | Secure remote access over your Tailnet   |

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with the Compose plugin (v2+)
- A [Tailscale](https://tailscale.com) account

## Getting Started

### 1. Create your `.env` file

```bash
cp .env.example .env
```

Then edit `.env` and fill in the three values:

| Variable            | How to get it                                                                                 |
|---------------------|-----------------------------------------------------------------------------------------------|
| `TS_AUTHKEY`        | [Tailscale admin → Settings → Keys](https://login.tailscale.com/admin/settings/keys) — create a reusable, ephemeral key |
| `N8N_ENCRYPTION_KEY`| Random 32-char string (see below) — **never change after first run**                         |
| `POSTGRES_PASSWORD` | Any strong password of your choice                                                            |

Generate an encryption key:

```bash
# Linux / macOS
openssl rand -hex 16

# PowerShell
-join ((1..32) | ForEach-Object { '{0:x}' -f (Get-Random -Max 16) })
```

### 2. Start the stack

```bash
docker compose up -d
```

### 3. Access n8n

| Method     | URL                                          |
|------------|----------------------------------------------|
| Local      | http://localhost:5678                        |
| Tailscale  | https://n8n.\<your-tailnet-name\>.ts.net     |

The Tailscale hostname is set by the `hostname: n8n` field in `compose.yaml`. You can find your exact URL in the [Tailscale admin console](https://login.tailscale.com/admin/machines) after the container registers.

Complete the first-run setup at either URL to create your admin account.

## Stopping and Starting

```bash
# Stop (keeps data)
docker compose down

# Stop and delete all data (destructive)
docker compose down -v
```

## Configuration

All configuration is managed via the `.env` file and `compose.yaml`.

### Key n8n variables

| Variable                  | Default              | Description                              |
|---------------------------|----------------------|------------------------------------------|
| `N8N_ENCRYPTION_KEY`      | *(required)*         | Encrypts stored credentials              |
| `DB_TYPE`                 | `postgresdb`         | Database type                            |
| `DB_POSTGRESDB_HOST`      | `postgres`           | Postgres hostname (Docker service name)  |
| `DB_POSTGRESDB_DATABASE`  | `n8n`                | Database name                            |
| `DB_POSTGRESDB_USER`      | `n8n`                | Database user                            |
| `DB_POSTGRESDB_PASSWORD`  | from `.env`          | Database password                        |

For a full list of n8n environment variables see the [n8n configuration docs](https://docs.n8n.io/hosting/configuration/environment-variables/).

### Tailscale serve config

`tailscale-serve.json` configures the Tailscale container to proxy HTTPS traffic on port 443 to n8n at `http://n8n:5678` within the Docker network. Edit this file to change the serve behavior (e.g. add Funnel for public internet access).

## Data Persistence

Data is stored in named Docker volumes:

| Volume           | Mounted at                    | Contains                         |
|------------------|-------------------------------|----------------------------------|
| `n8n_data`       | `/home/node/.n8n`             | Workflow files, local settings   |
| `postgres_data`  | `/var/lib/postgresql/data`    | All workflow and execution data  |
| `tailscale_data` | `/var/lib/tailscale`          | Tailscale node state and keys    |

## Upgrading n8n

```bash
docker compose pull n8n
docker compose up -d n8n
```

## Backup

Back up the Postgres database with:

```bash
docker compose exec postgres pg_dump -U n8n n8n > backup.sql
```

Restore with:

```bash
docker compose exec -T postgres psql -U n8n n8n < backup.sql
```
