<p align="center">
  <img src="logos/dark.png" alt="Infodays CTF" width="200">
</p>

<h1 align="center">Infodays CTF Platform</h1>

<p align="center">
  <strong>A production-grade Capture The Flag platform built for 100+ teams on Kubernetes</strong>
</p>

<p align="center">
  <a href="#architecture"><img src="https://img.shields.io/badge/infra-Kubernetes_on_DigitalOcean-0080FF?style=flat-square&logo=digitalocean&logoColor=white" alt="DigitalOcean"></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/IaC-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform"></a>
  <a href="#challenges"><img src="https://img.shields.io/badge/challenges-26_across_8_categories-00C4FF?style=flat-square" alt="Challenges"></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/platform-CTFd-1a1a2e?style=flat-square" alt="CTFd"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="License"></a>
</p>

<p align="center">
  Infodays CTF is the infrastructure behind the annual Infodays cybersecurity competition. It provisions a full Kubernetes cluster, deploys CTFd with custom branding, spins up isolated per-team challenge instances, and scales to handle hundreds of concurrent players — all from a single <code>bootstrap.sh</code> command.
</p>

---

## Overview

This repository contains **everything** needed to run a large-scale CTF competition:

- **Infrastructure as Code** — Terraform provisions a DOKS cluster, container registry, ingress, TLS certificates, and DNS
- **Challenge Orchestration** — A custom FastAPI controller manages per-team challenge pods with on-demand start/stop
- **Cryptographic Flag Isolation** — HMAC-derived flags unique to each team make cross-team flag sharing impossible
- **Custom CTFd Plugin** — Start/stop buttons in the challenge modal, anti-cheat detection, and a Blue Lock-themed UI
- **100-Team Scale** — Load-tested with 400 concurrent users (50 teams x 4 players), ProxySQL read/write splitting, MySQL GTID replication
- **Network Hardening** — Default-deny policies, namespace isolation, Pod Security Standards, and RBAC least-privilege

## Architecture

```
                        ┌──────────────────────────────────────────┐
                        │           DigitalOcean Cloud             │
                        │                                          │
     Internet           │   ┌──── DOKS Cluster (3-5 nodes) ────┐  │
        │                │   │                                    │  │
        ▼                │   │  ┌─────────┐    ┌──────────────┐  │  │
   Load Balancer ────────┼──▶│  │  nginx   │───▶│   CTFd (x5)  │  │  │
        │                │   │  │ ingress  │    │  + plugin    │  │  │
        │                │   │  └─────────┘    └──────┬───────┘  │  │
        │                │   │                         │          │  │
        │                │   │                         ▼          │  │
        │                │   │  ┌──────────────────────────────┐  │  │
        │                │   │  │      Controller API (x8)     │  │  │
        │                │   │  │  activate / deactivate / status│  │  │
        │                │   │  └──────────────┬───────────────┘  │  │
        │                │   │                  │                  │  │
   NodePort (direct) ───┼──▶│  ┌───────────────▼──────────────┐  │  │
                        │   │  │    Challenge Pods (per-team)  │  │  │
                        │   │  │  web │ pwn │ crypto │ misc │… │  │  │
                        │   │  └──────────────────────────────┘  │  │
                        │   │                                    │  │
                        │   │  ┌──────────┐ ┌───────┐ ┌───────┐ │  │
                        │   │  │ MySQL    │ │ProxySQL│ │ Redis │ │  │
                        │   │  │ primary+ │◀┤ r/w   │ │(AOF)  │ │  │
                        │   │  │ replica  │ │ split  │ └───────┘ │  │
                        │   │  └──────────┘ └───────┘            │  │
                        │   └────────────────────────────────────┘  │
                        │                                          │
                        │   ┌────────────┐  ┌────────────────────┐ │
                        │   │    DOCR     │  │ Spaces (TF state)  │ │
                        │   │  (images)   │  │                    │ │
                        │   └────────────┘  └────────────────────┘ │
                        └──────────────────────────────────────────┘
```

### Key Components

| Component | Description |
|-----------|-------------|
| **Terraform** | Provisions DOKS cluster, DOCR registry, nginx ingress, cert-manager, DNS records |
| **Controller API** | FastAPI service that manages challenge pod lifecycle (scale 0↔1 per team) |
| **Lifetime Daemon** | Polls every 5 min, auto-scales expired challenge instances to zero |
| **Bulk Spawner** | Pre-creates all (team x challenge) K8s resources at replicas=0 for instant start |
| **CTFd Plugin** | Flask Blueprint with Start/Stop UI, controller proxy, team-flag validation, cheat detection |
| **ProxySQL** | Read/write splitting between MySQL primary and replica |
| **Monitoring** | Grafana Alloy + Loki log aggregation, Kubernetes event exporter, Hubble network flows |

## Challenges

**26 challenges** across 8 categories, all containerized with per-team flag isolation:

| Category | Count | Type | Port |
|----------|-------|------|------|
| Web | 8 | HTTP service | 8080 |
| Crypto | 5 | Service / Static | 8080 |
| Reversing | 4 | Static binary | — |
| Pwn | 4 | TCP binary | 1337 |
| Misc | 3 | Service / Static | 4444 |
| Forensics | 2 | Static download | — |
| OSINT | — | Static | — |
| General | — | Static | — |

Each service challenge runs in its own pod per team. Static challenges generate per-team zip downloads on the fly with HMAC-derived flags baked in.

## Quick Start

### Prerequisites

- [Terraform](https://www.terraform.io/) >= 1.5
- [doctl](https://docs.digitalocean.com/reference/doctl/) (DigitalOcean CLI)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Docker](https://docs.docker.com/get-docker/) with BuildKit
- A DigitalOcean account with API token and Spaces credentials

### One-Command Deploy

```bash
# Set your credentials
export DIGITALOCEAN_TOKEN="your-do-token"
export AWS_ACCESS_KEY_ID="your-spaces-access-key"
export AWS_SECRET_ACCESS_KEY="your-spaces-secret-key"

# Deploy everything
bash scripts/bootstrap.sh
```

The bootstrap script handles:
1. Terraform state bucket creation
2. Cluster + registry provisioning (3-pass Terraform)
3. CTFd stack deployment (MySQL, Redis, ProxySQL, CTFd)
4. Controller API + daemon deployment
5. Network policies and RBAC
6. Challenge image building and deployment
7. CTFd configuration and team import

### Manual Step-by-Step

<details>
<summary>Click to expand manual deployment steps</summary>

```bash
# 1. Bootstrap Terraform state bucket
terraform -chdir=infra/spaces-bootstrap apply \
  -var="do_token=$DIGITALOCEAN_TOKEN" \
  -var="do_spaces_access_key=$AWS_ACCESS_KEY_ID" \
  -var="do_spaces_secret_key=$AWS_SECRET_ACCESS_KEY" \
  -auto-approve

# 2. Provision cluster (3-pass)
terraform -chdir=infra/terraform init \
  -backend-config="access_key=$AWS_ACCESS_KEY_ID" \
  -backend-config="secret_key=$AWS_SECRET_ACCESS_KEY"

terraform -chdir=infra/terraform apply \
  -target=digitalocean_kubernetes_cluster.infodays \
  -target=digitalocean_container_registry.infodays \
  -auto-approve

doctl kubernetes cluster kubeconfig save infodays-ctf

terraform -chdir=infra/terraform apply \
  -target=kubernetes_namespace.cert_manager \
  -target=kubernetes_namespace.ctfd \
  -target=kubernetes_namespace.challenges \
  -target=helm_release.ingress_nginx \
  -target=helm_release.cert_manager \
  -auto-approve

terraform -chdir=infra/terraform apply -auto-approve

# 3. Deploy CTFd stack
kubectl apply -f k8s/ctfd/

# 4. Configure MySQL replication
bash scripts/setup-mysql-replication.sh

# 5. Deploy controller
kubectl apply -f k8s/controller/

# 6. Import teams (CSV: team_name,player_name,email,password)
python3 scripts/import-teams.py data/teams.csv \
  --ctfd-url https://ctfd.infodays.net \
  --admin-token "$CTFD_ADMIN_TOKEN"

# 7. Deploy challenges
bash scripts/deploy-all-challenges.sh
```

</details>

## Project Structure

```
infodays-ctf/
├── infra/
│   ├── spaces-bootstrap/        # One-time S3-compatible state bucket
│   ├── terraform/               # Main IaC (cluster, registry, ingress, DNS, certs)
│   └── tests/                   # Infrastructure validation scripts
├── controller/                  # Challenge orchestration (FastAPI + daemon)
│   ├── api.py                   # /activate, /deactivate, /status, /health
│   ├── bulk_spawn.py            # Pre-create all team×challenge resources
│   ├── daemon.py                # Auto-expire running instances
│   ├── flag.py                  # HMAC flag derivation
│   └── import_flags.py          # Push per-team flags to CTFd
├── ctfd-plugin/                 # Custom CTFd plugin
│   ├── __init__.py              # Flask Blueprint (1350 LOC)
│   └── assets/                  # JS, CSS, logos, background video
├── challenges/
│   ├── base-images/             # Dockerfiles: web, pwn, misc, crypto, forensics, ...
│   └── manifests/               # YAML challenge definitions (26 challenges)
├── k8s/                         # Kubernetes manifests
│   ├── ctfd/                    # CTFd stack (MySQL, Redis, ProxySQL, ingress)
│   ├── controller/              # Controller deployments + RBAC
│   ├── monitoring/              # Grafana Alloy, Loki, event exporter
│   ├── network-policies/        # Default-deny + allowlists
│   └── rbac/                    # Least-privilege roles
├── scripts/                     # Automation (deploy, backup, import, teardown)
├── tests/                       # Unit, integration, load, network isolation
└── docs/                        # Runbook, checklist, disaster recovery
```

## Security

This platform was designed with competition security as a first-class concern:

- **Cryptographic flag isolation** — Each team gets unique HMAC-derived flags (`HMAC(master_secret, team_id:challenge_id)`). Sharing a flag between teams is detected and logged
- **Network policies** — Default-deny in all namespaces. Challenge pods can only receive ingress traffic and resolve DNS; they cannot reach the K8s API, cloud metadata, CTFd, or other teams' pods
- **Pod Security Standards** — Restricted PSS enforced at the namespace level
- **RBAC least-privilege** — Controller has scoped permissions only in the `challenges` namespace
- **ProxySQL isolation** — Read replicas serve SELECT queries; writes go only to the primary
- **Rate limiting** — nginx rate limits on the CTFd login endpoint
- **Cheat detection** — Cross-team flag submission is caught in real-time and logged to an audit table

## Operations

### Backup & Restore

```bash
# Backup MySQL
bash scripts/backup-mysql.sh

# Restore from backup
bash scripts/restore-mysql.sh backups/ctfd-backup-YYYYMMDD-HHMMSS.sql
```

### Monitoring

The platform ships with Grafana Alloy for log aggregation and metrics collection. See [`k8s/monitoring/`](k8s/monitoring/) for the full observability stack.

### Load Testing

```bash
# Run the k6 load test scenario (200 VUs, 45 min soak)
k6 run tests/load/k6-ctf-scenario.js
```

Validated at 200 VUs (50 teams x 4 players) with 0.00% error rate. See [`docs/`](docs/) for the full runbook and pre-event checklist.

## Docs

| Document | Description |
|----------|-------------|
| [Event Day Runbook](docs/event-day-runbook.md) | Step-by-step guide for competition day |
| [Pre-Event Checklist](docs/pre-event-checklist.md) | Verification steps before go-live |
| [Disaster Recovery](docs/disaster-recovery.md) | Backup, restore, and failover procedures |
| [Flag Integrity](docs/flag-integrity.md) | How the HMAC flag system works |
| [Challenge Creator Guide](CHALLENGE-CREATOR-GUIDE.md) | How to write and deploy new challenges |

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Cloud | DigitalOcean (DOKS, DOCR, Spaces, DNS) |
| IaC | Terraform >= 1.5 |
| Orchestration | Kubernetes (Cilium CNI) |
| Platform | CTFd with custom plugin |
| Controller | Python 3.11 / FastAPI / uvicorn |
| Database | MySQL 8 (GTID replication) + ProxySQL 2.x |
| Cache | Redis 7 (AOF persistence) |
| Ingress | nginx-ingress + cert-manager (Let's Encrypt) |
| Monitoring | Grafana Alloy + Loki |
| Load Testing | k6 |
| CI/CD | Bash automation scripts |

## License

MIT
