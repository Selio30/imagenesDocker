# MediaStack — Self-Hosted Photo & Video Library (Immich)

Docker Compose deployment of [Immich](https://immich.app/), a self-hosted alternative to Google Photos, with machine-learning search, hardware transcoding and an external read-only library.

> This stack used to include Jellyfin and the ARR suite. Those services were removed in October 2026; the directory and the Compose project keep the `mediastack` name so existing deployments and volumes still match.

---

## Key Features

- **Photo and video backup** from the Immich mobile apps and web interface
- **Smart search and face recognition** through a dedicated machine-learning container, limited to 1.5 CPUs and 2 GB of RAM
- **Hardware transcoding** with Intel QuickSync (`/dev/dri`)
- **External library** — existing media on the host is mounted read-only
- **Health-checked startup** — Immich waits for PostgreSQL and Valkey to be ready
- **Pinned major version** — `IMMICH_VERSION=v4` receives updates without jumping to a release with breaking changes

## Technical Stack

| Service | Image | Purpose |
|---|---|---|
| `immich-server` | `ghcr.io/immich-app/immich-server:v4` | Web interface, API and background jobs |
| `immich-machine-learning` | `ghcr.io/immich-app/immich-machine-learning:v4` | Smart search and face recognition |
| `immich-postgres` | `ghcr.io/immich-app/postgres:14-vectorchord0.4.3-pgvectors0.2.1` | Database with vector search |
| `immich-redis` | `valkey/valkey:9` | Job queue |

---

## 🏗️ Architecture

```mermaid
graph LR
    U["📱 Mobile app / Browser"] -->|":18000"| SRV["immich-server"]

    subgraph "media_network"
        SRV --> DB[("immich-postgres")]
        SRV --> RC[("immich-redis<br/>Valkey")]
        SRV --> ML["immich-machine-learning"]
    end

    SRV --> UP["/mnt/datos_docker/immich/upload"]
    SRV -.->|"read-only"| EXT["/mnt/datos_docker"]
    DB --> PG["/mnt/datos_docker/immich/postgres"]
    ML --> MC["Volume: immich-ml-cache"]
```

## 📂 Files and Data

| Path | Purpose |
|---|---|
| `docker-compose.yml` | Service definitions, networks, volumes and port mapping |
| `Makefile` | Commands for deployment, logs and updates |
| `.env` | Database credentials and Immich version; created on first run, ignored by Git |
| `/mnt/datos_docker/immich/upload` | Uploaded photos and videos. **Back this up** |
| `/mnt/datos_docker/immich/postgres` | PostgreSQL data |
| `/mnt/datos_docker` | Visible inside Immich as `/mnt/media_externa` (read-only), to add external libraries |

---

## Installation & Setup

### Prerequisites

- Docker Engine and Docker Compose v2
- GNU Make
- 6 GB of RAM recommended
- Intel iGPU with `/dev/dri`. If your host has none, remove the `devices` block from `docker-compose.yml`

### Quick Start

```bash
# 1. Clone the repository
git clone git@github.com:Selio30/imagenesDocker.git
cd imagenesDocker/Multimedia/MediaStack

# 2. Create .env. This first run stops on purpose so you can set a password
make init

# 3. Change DB_PASSWORD in .env (letters and numbers only), then deploy
make init

# 4. Check that every service is healthy
make status
```

If your data does not live in `/mnt/datos_docker`, change those paths in `docker-compose.yml` before deploying.

Immich is available at `http://localhost:18000`, or at the server's IP address from your LAN. The first account you create is the administrator.

---

## Configuration

| Variable | Default | Description |
|---|---|---|
| `DB_PASSWORD` | `change_me` | Database password. The stack will not start until you change it |
| `DB_USERNAME` | `postgres` | Database user |
| `DB_DATABASE_NAME` | `immich` | Database name |
| `DB_HOSTNAME` | `immich-postgres` | Internal service name |
| `IMMICH_VERSION` | `v4` | Major version to follow, or an exact one such as `v4.0.1` |

## Usage

| Command | Description |
|---|---|
| `make init` | First deployment |
| `make up` / `make down` | Start or stop the stack |
| `make restart` | Restart all services |
| `make status` | Show container status |
| `make logs` | Logs from every service |
| `make logs-immich` / `make logs-ml` / `make logs-db` | Logs from a single service |
| `make update` | Pull new images and redeploy |
| `make shell-immich` | Open a shell in the Immich server |
| `make clean` | Remove containers; your data is preserved |

---

## Maintenance

### Backup

Back up the database and the uploaded files together:

```bash
docker compose -p mediastack exec -T immich-postgres pg_dumpall --clean --if-exists -U postgres | gzip > immich_db.sql.gz
```

Then copy `/mnt/datos_docker/immich/upload` to another disk or machine.

### Updates

`make update` stays within the major version set in `IMMICH_VERSION`. Before moving to a new major version, read the [Immich release notes](https://github.com/immich-app/immich/releases) and update the mobile apps first.

> **PostgreSQL:** do not change the major version of the `immich-postgres` image on an existing deployment. A newer PostgreSQL cannot read the old data directory; you need to export the database and import it again.

## Security Considerations

- Port `18000` is reachable from the LAN. For Internet access, use a reverse proxy with HTTPS or a VPN.
- PostgreSQL and Valkey are only reachable inside `media_network`.
- The external library mount covers all of `/mnt/datos_docker`, although read-only. Point it to a specific directory if you keep other data there.

---

## Author

**Sergio Barbero** - [Selio30](https://www.linkedin.com/in/Selio30)
