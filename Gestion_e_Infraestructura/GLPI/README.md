# GLPI — IT Asset Management Stack

Production-grade containerized deployment of [GLPI](https://glpi-project.org/), the enterprise open-source IT Asset Management, Help Desk, and Service Desk platform, backed by MariaDB with health-checked dependency orchestration.

This stack provides a fully isolated, reproducible environment orchestrated via Docker Compose and managed through a unified Makefile interface. Secrets are externalised via `.env`, the web interface is loopback-bound by default, and the database container must pass a built-in healthcheck before the application container starts — eliminating race conditions on first boot.

---

## Key Features

- **Full GLPI Suite** — IT inventory, incident tracking, change management, reporting, and asset lifecycle management
- **MariaDB 10.11 Backend** — Purpose-configured relational storage with health-checked startup coordination and persistent volume mounts
- **Secrets Externalised** — All credentials sourced from `.env` (gitignored); no hardcoded secrets in the compose manifest
- **Localhost-Bound by Default** — GLPI web interface binds exclusively to `127.0.0.1:8080`, reducing the attack surface on shared hosts and lab environments
- **Native Healthcheck Gating** — GLPI container waits for MariaDB to pass `healthcheck.sh --connect --innodb_initialized` before starting
- **One-command Bootstrap** — `make init` checks `.env`, deploys the entire stack and installs GLPI automatically
- **Official Image** — Uses the image maintained by the GLPI project, pinned to a release branch
- **Granular Lifecycle Management** — Makefile targets for `up`, `down`, `restart`, `logs`, `status`, and `clean`
- **Timezone-Aware** — Configurable via `TIMEZONE` environment variable (default: `Europe/Madrid`)
- **Compose Lint Compliance** — Clean `docker compose config` validation; no warnings on orphan or dependency resolution
- **Scalable Architecture** — Removed hardcoded container names to allow parallel deployments on the same Docker host

---

## Technical Stack

| Component         | Technology                           |
|-------------------|--------------------------------------|
| **Web App** | GLPI (`glpi/glpi:12.0`)          |
| **Database** | MariaDB 10.11                        |
| **Orchestration** | Docker Compose v2                    |
| **Automation** | GNU Make >= 4.0                      |
| **Secret Mgmt** | `.env` file (externalised)           |

---

## 🚶 Diagram Walkthrough

The flowchart below captures the end-to-end traversal of a user request through the stack, from network ingress to database persistence and back.

```mermaid
flowchart LR
    U["👤 User / Agent"] -->|"HTTP :8080<br/>(loopback)"| G["🌐 GLPI Web Container"]
    G -->|"TCP :3306<br/>mariadb DNS"| M["🔐 MariaDB Container"]
    M -->|"Result sets"| G
    G -->|"Session / plugins<br/>read & write"| V1["📁 glpi_data Volume<br/>(named volume)"]
    M -->|"InnoDB persistence"| V2["📁 db_data Volume<br/>./db_data"]
    G -->|"HTML / JSON"| U
```

| Step | Source | Target | Action |
|------|--------|--------|--------|
| 1 | User | GLPI Web | HTTP request on `127.0.0.1:8080` |
| 2 | GLPI Web | glpi_data Volume | Load PHP session, plugin config, cached templates |
| 3 | GLPI Web | MariaDB | SQL queries (auth, CRUD, search) |
| 4 | MariaDB | db_data Volume | InnoDB page reads and writes |
| 5 | MariaDB | GLPI Web | Return result sets |
| 6 | GLPI Web | glpi_data Volume | Write session state, cache fragments |
| 7 | GLPI Web | User | Rendered HTML page or JSON payload |

---

## 🗺️ System Workflow

The sequence diagram models the three canonical operations in a GLPI session — authentication, ticket creation, and inventory search — showing every cross-component interaction.

```mermaid
sequenceDiagram
    participant U as User / Agent
    participant A as Apache 2.4 + PHP<br/>(GLPI Web)
    participant S as GLPI Engine
    participant F as glpi_data Volume
    participant M as MariaDB 10.11
    participant D as db_data Volume

    Note over U,D: ─── Phase 1: Authentication ───
    U->>A: POST /login.php (user, password)
    A->>S: Bootstrap session, load plugin manifest
    S->>F: Read plugin config + session files
    F-->>S: Plugin metadata
    S->>M: SELECT id, name, password_hash<br/>FROM glpi_users WHERE name = ?
    M->>D: InnoDB index seek
    D-->>M: Leaf page
    M-->>S: User row
    S->>M: UPDATE glpi_users SET last_login = NOW()
    M-->>S: OK
    S-->>U: Set session cookie, 302 redirect to /front/central.php

    Note over U,D: ─── Phase 2: Ticket Creation ───
    U->>A: POST /front/ticket.form.php (title, description, urgency)
    A->>S: Dispatch to Ticket::add()
    S->>M: INSERT INTO glpi_tickets (name, content, urgency, status, ...)
    M->>D: InnoDB transaction commit
    D-->>M: ACK
    M-->>S: Auto-increment ID
    S->>F: Write session state
    S-->>U: 302 redirect to /front/ticket.form.php?id=XX

    Note over U,D: ─── Phase 3: Inventory Search ───
    U->>A: GET /front/computer.php?search=...&start=0
    A->>S: Dispatch to Search::show()
    S->>M: SELECT c.*, l.name, ...
    S->>M: FROM glpi_computes c
    S->>M: LEFT JOIN glpi_locations l ...
    S->>M: WHERE c.name LIKE ...
    M->>D: InnoDB range scan + JOIN
    D-->>M: Matching pages
    M-->>S: Result set (paginated)
    S->>F: Cache rendered table fragment
    S-->>U: HTML table with pagination controls
```

---

## 🏗️ Architecture Components

The system decomposes into four logical layers. The diagram below shows the static structure and dependency graph of every runtime component, from the Docker network down to the filesystem.

```mermaid
graph TB
    subgraph L1["Layer 1 — Access & Routing"]
        NW["Docker Bridge Network<br/>(glpi_default)<br/>172.x.0.0/16"]
        P8080["Host Mapping<br/>127.0.0.1:8080 → :80"]
    end

    subgraph L2["Layer 2 — Web Application"]
        G["GLPI Container"]
        A2["Apache 2.4<br/>mod_php / php-fpm"]
        PHP["PHP 8.x<br/>Extensions: mysqli, gd,<br/>session, json, xml, mbstring"]
        PL["GLPI Plugins<br/>FusionInventory,<br/>Accounts, Fields, ..."]
        G --- A2
        G --- PHP
        G --- PL
    end

    subgraph L3["Layer 3 — Persistence"]
        M["MariaDB Container"]
        I["InnoDB Engine<br/>ACID transactions<br/>Row-level locking"]
        M --- I
    end

    subgraph L4["Layer 4 — Storage"]
        VG["Named Volume<br/>glpi_data<br/>→ /var/glpi<br/>Type: application"]
        VD["Host Bind Mount<br/>./db_data<br/>→ /var/lib/mysql<br/>Type: database"]
    end

    NW -->|"port mapping"| P8080
    P8080 --> G
    G -->|"TCP :3306<br/>via service DNS"| M
    G --> VG
    M --> VD

    classDef infra fill:#f5f5f5,stroke:#666,stroke-width:1px,color:#333
    classDef app fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef db fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#bf360c
    classDef vol fill:#e8f5e9,stroke:#2e7d32,stroke-width:1px,color:#1b5e20

    class NW,P8080 infra
    class G,A2,PHP,PL app
    class M,I db
    class VG,VD vol
```

### Layer Responsibilities

| Layer | Components | Function |
|-------|------------|----------|
| **Access** | Docker bridge network, host port 127.0.0.1:8080 | Routes external traffic into the container namespace; loopback binding blocks remote access |
| **Web Application** | Apache 2.4, PHP 8.x with extensions, GLPI engine, community plugins | Serves the web UI, executes business logic (tickets, inventory, reporting), applies middleware |
| **Persistence** | MariaDB 10.11, InnoDB storage engine | Stores all relational data: users, tickets, computers, software licenses, configurations |
| **Storage** | Named volume (`glpi_data`) and host bind mount (`./db_data`) | Preserves state across container restarts and rebuilds; gitignored to prevent credential leakage |

---

## ⚙️ Container Lifecycle

### Build Process

This stack consumes pre-built Docker images, so the "build" phase is a pull-and-deploy cycle orchestrated by Compose. No custom Dockerfile is involved.

```mermaid
flowchart LR
    A["make init"] --> B["docker compose up -d"]
    B --> C{"Image cached<br/>locally?"}
    C -->|"No"| D["Pull from Docker Hub<br/>mariadb:10.11<br/>glpi/glpi:12.0"]
    C -->|"Yes"| E["Use local layer cache"]
    D --> E
    E --> F["Create glpi_default<br/>bridge network"]
    F --> G["Persistent volumes<br/>db_data, glpi_data<br/>(mkdir if absent)"]
    G --> H["Start mariadb container<br/>with healthcheck"]
    H --> I["InnoDB initialisation<br/>Run init scripts<br/>Healthcheck: pass"]
    I --> J["Start glpi container<br/>(depends_on: healthy)"]
    J --> K["Apache 2.4 listens<br/>PHP extensions load<br/>GLPI boot sequence"]
```

### Runtime Process

```mermaid
stateDiagram-v2
    state "Container Created<br/>by Docker Engine" as S
    state "Apache Initialisation<br/>mod_php, virtual hosts" as A
    state "PHP Extension Load<br/>mysqli, gd, session, json, xml" as P
    state "DB Connection Test<br/>TCP :3306 → mariadb" as D
    state "Automatic Install<br/>(first boot only)" as I
    state "Steady State<br/>GLPI login portal" as H
    state "CrashLoopBackOff" as C

    [*] --> S: docker compose up
    S --> A: Entrypoint executes
    A --> P: apache2 starts
    P --> D: PHP connects to mariadb:3306

    D --> I: No glpidb schema found
    I --> H: Installation completed
    D --> H: Existing schema detected

    H --> C: Unrecoverable error<br/>(OOM, config corruption)
    C --> S: restart: unless-stopped

    H --> [*]: docker compose down
```

---

## 📂 File-by-File Guide

| Path | Type | Purpose |
|------|------|---------|
| `docker-compose.yml` | Compose manifest | Declares the two services (`mariadb`, `glpi`) with healthcheck gating, environment injection, volume mounting, and loopback port binding |
| `Makefile` | Build automation | GNU Make wrapper around Compose; provides `init`, `up`, `down`, `restart`, `logs`, `status`, `logs-db`, `logs-web`, and `clean` targets with coloured output |
| `.env.example` | Environment template | Template for externalised secrets (`MARIADB_ROOT_PASSWORD`, `MARIADB_PASSWORD`, `TIMEZONE`); safe to commit |
| `.gitignore` | Git exclusion rules | Prevents `.env`, `db_data/`, the old `glpi_data/`, IDE artifacts, and log files from being tracked |
| `README.md` | Documentation | This file — architecture guide, configuration reference, and operational manual |
| `db_data/` | Directory (auto) | MariaDB InnoDB data directory. Created on first `make init`. **Do not modify manually.** Gitignored. |
| `glpi_data` | Named volume | GLPI configuration, encryption key, uploaded documents, logs and marketplace plugins (`/var/glpi`). |

---

## Installation & Setup

### Prerequisites

- Docker Engine >= 24.x
- Docker Compose plugin (v2)
- GNU Make >= 4.0

### Step-by-Step

```bash
# 1. Clone the repository
git clone git@github.com:Selio30/imagenesDocker.git
cd imagenesDocker/Gestion_e_Infraestructura/GLPI

# 2. Create the environment file from the safe template
cp .env.example .env

# 3. Edit .env with your own secrets:
#    - MARIADB_ROOT_PASSWORD (change the default)
#    - MARIADB_PASSWORD      (change the default)
#    - TIMEZONE              (optional, defaults to Europe/Madrid)

# 4. Deploy the stack — it refuses to start while the default passwords are in place
make init

# 5. Confirm both services are healthy
make status
```

The GLPI web interface is now available at [http://localhost:8080](http://localhost:8080).

> **First login:** GLPI installs itself on the first start, with no web wizard. It creates the default accounts `glpi`, `tech`, `normal` and `post-only`, whose password is the same as the user name (`postonly` for the last one). **Change them or disable them before giving anyone access.**

### Migrating from the `diouxx/glpi` image

Earlier versions of this stack used a community image that kept the whole application in `./glpi_data`. The official image stores only the data, in a named volume.

1. Back up the database and the old directory while the previous version is still running:

   ```bash
   docker compose -p glpi exec -T mariadb sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"' > glpi_backup.sql
   sudo tar czf glpi_data_backup.tar.gz glpi_data
   make down
   ```

2. Update the repository and copy the configuration, the encryption key and the documents into the new volume:

   ```bash
   docker compose -p glpi run --rm --no-deps --user root \
     -v "$PWD/glpi_data:/old:ro" --entrypoint sh glpi \
     -c 'cp -a /old/config /old/files /old/marketplace /var/glpi/ && chown -R www-data:www-data /var/glpi'
   ```

3. Run `make up`. GLPI updates the database schema on start; follow it with `make logs-web`.
4. Reinstall your plugins from the marketplace, in versions compatible with the new GLPI.

---

## Configuration

### Environment Variables (`.env`)

All sensitive configuration is externalised. Copy `.env.example` to `.env` and populate:

| Variable                  | Default                  | Description                    |
|---------------------------|--------------------------|--------------------------------|
| `MARIADB_ROOT_PASSWORD`   | `cambiame_root_password` | MariaDB root password          |
| `MARIADB_DATABASE`        | `glpidb`                 | GLPI database name             |
| `MARIADB_USER`            | `glpi_user`              | GLPI application database user |
| `MARIADB_PASSWORD`        | `cambiame_glpi_password` | GLPI application password      |
| `TIMEZONE`                | `Europe/Madrid`          | Container time zone            |
| `GLPI_VERSION`            | `12.0`                   | GLPI release branch            |
| `GLPI_PORT`               | `8080`                   | Host port for the web interface |

> The `.env` file is excluded from version control (`.gitignore`). Only `.env.example` — which contains placeholder values — is committed.

### Port Mapping

| Host Address | Host Port | Container Port | Service |
|--------------|-----------|----------------|---------|
| `127.0.0.1`  | `GLPI_PORT` (`8080`) | `80` | GLPI    |

NocoDB also uses port `8080` by default. Change one of them if both run on the same host.

### Persistent Volumes

| Source         | Container Path          | Owner   |
|----------------|-------------------------|---------|
| `./db_data`    | `/var/lib/mysql`        | MariaDB |
| `glpi_data` (named volume) | `/var/glpi` | GLPI    |

### Healthcheck (MariaDB)

```yaml
test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
interval: 10s
timeout: 5s
retries: 5
```

The GLPI service uses `depends_on: mariadb: condition: service_healthy` to guarantee it never starts before the database is ready for connections.

---

## Usage

### Makefile Commands

| Command        | Description                                |
|----------------|--------------------------------------------|
| `make help`    | Display available commands and services    |
| `make init`    | Check `.env` and deploy the stack          |
| `make up`      | Start all containers (detached)            |
| `make down`    | Stop and remove all containers             |
| `make restart` | Restart all services                       |
| `make status`  | Show container status                      |
| `make logs`    | Tail logs from all services (last 50 lines)|
| `make logs-db` | Tail logs from MariaDB only                |
| `make logs-web`| Tail logs from GLPI web only               |
| `make clean`   | Down with orphan removal; data preserved   |

### Typical Workflow

```bash
# First deployment
cp .env.example .env
# (edit .env with secure passwords)
make init
make status

# Daily operations
make logs-web
make logs-db

# Maintenance
make down
make up

# Full teardown (preserves data)
make clean

# Complete reset (destroys all data)
docker compose -p glpi down -v
sudo rm -rf db_data
```

---

## Author

**Sergio Barbero — Selio30** [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/Selio30/)
