# Nginx Log Monitoring Stack — Elasticsearch + Filebeat + Kibana

![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=for-the-badge&logo=kibana&logoColor=white)

A fully containerized log monitoring stack that collects, ships, stores, and visualizes Nginx access and error logs in real time using the EFK stack (Elasticsearch + Filebeat + Kibana) — all orchestrated with Docker Compose.

---

## Table of Contents

- [What This Project Does](#what-this-project-does)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Accessing the Services](#accessing-the-services)
- [Key Design Decisions](#key-design-decisions)
- [Challenges & Fixes](#challenges--fixes)
- [What I Learned](#what-i-learned)

---

## What This Project Does

This project sets up a **production-inspired log monitoring pipeline** using Docker. Every time a user visits the Nginx web server, their request is automatically logged, shipped to Elasticsearch, and made searchable and visual in Kibana — without any manual intervention.

**Real-world use case:** In production, this same pattern is used by engineering teams to monitor web server traffic, detect errors, track response times, and alert on anomalies.

---

## Architecture

```
                    ┌─────────────────────────────────────────────┐
                    │           Docker Network: elk (bridge)       │
                    │                                             │
  Browser ─────────►  [Nginx :80]                                │
  http://localhost  │      │                                      │
                    │      │ writes logs                          │
                    │      ▼                                      │
                    │  [Docker Volume: nginx-logs]                │
                    │      │                                      │
                    │      │ reads logs                           │
                    │      ▼                                      │
                    │  [Filebeat]──────────────────────────────►  │
                    │                    ships to                 │
                    │                      ▼                      │
                    │            [Elasticsearch :9200]            │
                    │                      │                      │
                    │                      │ queries              │
                    │                      ▼                      │
  Browser ─────────►        [Kibana :5601]                       │
  http://localhost:5601                                           │
                    └─────────────────────────────────────────────┘
```

---

## How It Works

### Step 1 — Nginx serves web traffic and writes logs
Nginx runs as a web server on port 80. Every incoming HTTP request generates a log entry written to:
- `/var/log/nginx/access.log` — all incoming requests (IP, method, status code, user agent)
- `/var/log/nginx/error.log` — any server errors

These log files are stored in a **shared Docker volume** (`nginx-logs`).

### Step 2 — Filebeat ships logs to Elasticsearch
Filebeat continuously watches both log files from the shared volume. The moment a new log line is written, Filebeat picks it up and ships it to Elasticsearch into an index named `filebeat-7.5.0-*`.

### Step 3 — Elasticsearch stores and indexes logs
Elasticsearch acts as the database. It stores every log entry as a JSON document, making it fully searchable and aggregatable.

### Step 4 — Kibana visualizes everything
Kibana connects to Elasticsearch and allows you to search, filter, and visualize logs through a browser-based UI at `http://localhost:5601`.

---

## Tech Stack

| Service | Image | Version | Purpose |
|---|---|---|---|
| Nginx | `nginx:1.19.0-alpine` | 1.19.0 | Web server + log generator |
| Filebeat | `elastic/filebeat` | 7.5.0 | Log shipper |
| Elasticsearch | `elasticsearch` | 7.5.0 | Log storage + search engine |
| Kibana | `kibana` | 7.5.0 | Log visualization dashboard |

> **Why all version 7.5.0?** The Elastic Stack (Elasticsearch, Filebeat, Kibana) requires all components to run on the **same version**. Mixing versions causes incompatibility errors.

> **Why alpine for Nginx?** The alpine variant is ~5MB vs ~130MB for the standard image. Smaller images = faster builds, less attack surface, lower storage costs.

---

## Project Structure

```
docker-assignment/
├── docker-compose.yml          # Orchestrates all 4 services
├── nginx/
│   ├── Dockerfile              # Builds nginx image with actual log files
│   └── nginx.conf              # Custom nginx config with log format
├── elasticsearch/
│   └── Dockerfile              # Elasticsearch with single-node config
├── filebeat/
│   ├── Dockerfile              # Filebeat with correct file permissions
│   └── filebeat.yml            # Config: where to read logs, where to send
└── kibana/
    └── Dockerfile              # Kibana connected to Elasticsearch
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) (with Docker Desktop or Docker Engine)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2+)
- Minimum **2GB RAM** available for Docker (Elasticsearch is memory-intensive)

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repo-url>
cd docker-assignment
```

### 2. Start the stack

```bash
docker compose up -d
```

This single command will:
- Build all 4 Docker images from their respective Dockerfiles
- Create the `elk` bridge network
- Create the `nginx-logs` shared volume
- Start all containers in the correct order (Elasticsearch first, then Filebeat and Kibana once ES is healthy)

### 3. Wait for Elasticsearch to be healthy (~45 seconds)

```bash
docker ps
```

Wait until you see `(healthy)` next to the Elasticsearch container:

```
CONTAINER ID   IMAGE                   STATUS
xxx            docker-assignment-elasticsearch   Up 1 minute (healthy)
xxx            docker-assignment-nginx           Up 1 minute
xxx            docker-assignment-filebeat        Up 1 minute
xxx            docker-assignment-kibana          Up 1 minute
```

### 4. Generate some Nginx logs

Visit these URLs in your browser to create log entries:

```
http://localhost
http://localhost/test
http://localhost/hello
http://localhost/anything
```

### 5. Set up Kibana Index Pattern

1. Open `http://localhost:5601`
2. Go to **Management → Index Patterns**
3. Click **Create index pattern**
4. Enter: `filebeat-7.5.0-*`
5. Select `@timestamp` as the time filter field
6. Click **Create index pattern**

### 6. View logs in Kibana

1. Click **Discover** in the left sidebar
2. Set time range to **Last 1 hour**
3. Your Nginx logs are now searchable and visible!

---

## Accessing the Services

| Service | URL | Credentials |
|---|---|---|
| Nginx | http://localhost | — |
| Kibana | http://localhost:5601 | No login (Basic license) |
| Elasticsearch API | http://localhost:9200 | No login (Basic license) |

---

## Key Design Decisions

### 1. Shared Volume for Log Shipping
The most critical design decision — Nginx and Filebeat share a Docker named volume (`nginx-logs`). Without this, Filebeat would have no way to access Nginx's log files since each container has its own isolated filesystem.

```yaml
# Both services mount the same volume
nginx:
  volumes:
    - nginx-logs:/var/log/nginx   # writes here

filebeat:
  volumes:
    - nginx-logs:/var/log/nginx   # reads from here
```

### 2. Healthcheck Before Dependent Services Start
Filebeat and Kibana use `condition: service_healthy` — they only start after Elasticsearch is confirmed ready. This prevents connection errors on startup.

```yaml
depends_on:
  elasticsearch:
    condition: service_healthy
```

### 3. Removing Nginx Symlinks
By default, the official `nginx:alpine` image redirects log files to `stdout/stderr` via symlinks. This is good for Docker logging conventions but breaks Filebeat since it needs actual files. The Nginx Dockerfile explicitly removes these symlinks and creates real log files.

```dockerfile
RUN unlink /var/log/nginx/access.log && \
    unlink /var/log/nginx/error.log && \
    touch /var/log/nginx/access.log && \
    touch /var/log/nginx/error.log && \
    chown nginx:nginx /var/log/nginx/access.log && \
    chown nginx:nginx /var/log/nginx/error.log
```

### 4. Filebeat File Permissions
Filebeat enforces strict config file permissions — it refuses to start if the config file is group-writable. The Dockerfile explicitly sets correct ownership and permissions.

```dockerfile
RUN chown root:filebeat /usr/share/filebeat/filebeat.yml && \
    chmod go-w /usr/share/filebeat/filebeat.yml
```

### 5. Container Name Resolution
Filebeat connects to Elasticsearch using the container name as hostname — not an IP address. Docker's built-in DNS resolves container names within the same network.

```yaml
output.elasticsearch:
  hosts: ["elasticsearch:9200"]   # 'elasticsearch' = container name
```

---

## Challenges & Fixes

| Challenge | Root Cause | Fix Applied |
|---|---|---|
| Elasticsearch healthcheck failing | `curl` not available in ES image | Used `wget` as fallback in healthcheck command |
| Filebeat refusing to start | Config file had group-write permission (`-rw-rw-r--`) | Added `chmod go-w` in Dockerfile |
| Kibana/Filebeat not finding ES | Containers starting before ES was ready | Added `healthcheck` + `condition: service_healthy` |
| No logs reaching Elasticsearch | Nginx writing to symlinks (`/dev/stdout`) not real files | Removed symlinks in Nginx Dockerfile, created actual files |
| Old image being used after Dockerfile changes | Docker using cached layers | Used `docker compose down -v` + fresh rebuild |
| `apt-get` not found in ES image | ES image is CentOS-based, not Debian | Removed `apt-get` entirely; `curl` was already available |

---

## What I Learned

- **Multi-container orchestration** with Docker Compose — defining services, networks, and volumes in a single file
- **Docker networking** — how containers communicate using container names as DNS hostnames within a custom bridge network
- **Docker volumes** — how named volumes enable data sharing between containers with isolated filesystems
- **Healthchecks** — why `depends_on` alone is not enough and how `condition: service_healthy` ensures proper startup order
- **Layer caching** — how Docker caches Dockerfile layers and when to use `--no-cache` to force a fresh build
- **File permissions in containers** — how security-conscious tools like Filebeat enforce strict ownership rules
- **Log architecture** — how the EFK stack (Elasticsearch + Filebeat + Kibana) works as a production log pipeline
- **Debugging containers** — using `docker logs`, `docker exec`, `docker inspect` to diagnose real issues

---

## Stopping the Stack

```bash
# Stop containers but keep volumes
docker compose down

# Stop containers AND delete volumes (clears all log data)
docker compose down -v
```

---

## Future Improvements

- Enable Elasticsearch X-Pack security (`xpack.security.enabled=true`) with proper credentials
- Add Logstash for log parsing and transformation (making it a full ELK stack)
- Add Nginx rate limiting and custom error pages
- Set up Kibana dashboards and visualizations for traffic analytics
- Add resource limits (`mem_limit`, `cpus`) to all services for production safety
- Use Docker secrets instead of environment variables for credentials
- Add multi-platform build support (`linux/amd64`, `linux/arm64`) for ARM deployments