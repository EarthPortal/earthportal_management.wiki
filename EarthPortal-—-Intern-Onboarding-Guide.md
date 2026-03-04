# EarthPortal — Intern Onboarding Guide 

Welcome to the EarthPortal team. This document gives you everything you need to understand the project, set up your environment, and start contributing.

---

## Table of Contents

1. [Architecture Overview](#1-architecture-overview)
2. [Technology Stack](#2-technology-stack)
3. [Repository Structure](#3-repository-structure)
4. [Local Development Setup](#4-local-development-setup)
5. [Key Concepts to Know](#5-key-concepts-to-know)
6. [Services & Ports](#6-services--ports)
7. [Deployment](#7-deployment)
8. [Production Infrastructure](#8-production-infrastructure)
9. [Common Tasks & Commands](#9-common-tasks--commands)
10. [Useful Links](#10-useful-links)

---

## 1. Architecture Overview

EarthPortal is a distributed system made up of several components that work together:

```
┌──────────────────────────────────────────────────────────────┐
│                  Web UI (Rails — port 3000)                  │
│  User-facing interface: browse ontologies, search, manage    │
│  accounts, admin functions, dashboards                       │
└────────────────────┬─────────────────────────────────────────┘
                     │ HTTP calls (via ontologies_api_client gem)
                     ▼
┌──────────────────────────────────────────────────────────────┐
│              REST API (Sinatra — port 9393)                  │
│  All business logic: ontologies, terms, mappings, search,    │
│  annotation, recommendation, admin                           │
└──────┬──────────────┬───────────────┬───────────────────────┘
       │              │               │
  ┌────▼────┐  ┌──────▼──────┐  ┌────▼──────┐  ┌───────────┐
  │  Solr   │  │   4store    │  │   Redis   │  │   MGREP   │
  │  :8983  │  │   :9000     │  │   :6379   │  │  :55555   │
  │ (search)│  │ (RDF/SPARQL)│  │  (cache)  │  │  (text    │
  └─────────┘  └─────────────┘  └───────────┘  │   mining) │
                                                └───────────┘
┌──────────────────────────────────────────────────────────────┐
│           Background Processor (ncbo_cron daemon)            │
│  Parses ontology files, builds search indexes, generates     │
│  annotation dictionaries, computes metrics                   │
└──────────────────────────────────────────────────────────────┘
```

**Data flow example** — what happens when a user uploads an ontology:
1. User submits ontology file via Web UI
2. Web UI sends request to REST API (port 9393)
3. API stores the file and creates a submission record in 4store (RDF store)
4. `ncbo_cron` background daemon detects the new submission, parses it, indexes it in Solr, and generates the MGREP dictionary
5. Ontology is now searchable and usable for annotation

---

## 2. Technology Stack

### Backend

| Layer | Technology | Version |
|-------|-----------|---------|
| API framework | Sinatra (Ruby) | ~3.x |
| Web framework | Ruby on Rails | 7.0.8 |
| API web server | Unicorn | production |
| Web UI server | Puma / Passenger | — |
| Background jobs | ncbo_cron (custom daemon) | — |

### Data Stores

| Store | Technology | Purpose |
|-------|-----------|---------|
| RDF Triplestore | 4store | All ontology data (OWL, SKOS graphs) |
| Search index | Apache Solr 8 | Full-text search on ontology terms |
| Cache | Redis | Query cache, HTTP cache, analytics |
| Relational DB | MySQL 8.0 | Web UI sessions and user data only |
| File storage | Filesystem | Uploaded ontology files |

### Frontend (Web UI)

- **Templating:** Haml (HTML via Ruby templates)
- **CSS:** Bootstrap 4.2
- **JavaScript:** Stimulus.js + Turbo (Hotwire), jQuery, esbuild
- **Visualization:** D3.js, vis-network (ontology graph), Chart.js
- **SPARQL UI:** YASGUI (embedded SPARQL query editor)
- **Package manager:** Yarn 1.22.22

### Infrastructure

- **Containerization:** Docker + Docker Compose (development)
- **Deployment:** Capistrano (automated SSH deployment)
- **Web server / Reverse proxy:** Nginx (production)
- **OS (Production):** CentOS 7
- **Error monitoring:** Sentry
- **SSL:** Let's Encrypt (via Certbot)

### Key Ruby Gems to Know

```ruby
# Core
sinatra          # Lightweight web framework for the API
rails            # Full web framework for the UI
goo              # Graph-Oriented Objects — the ORM for RDF/SPARQL (custom NCBO gem)

# Data
ontologies_linked_data   # Core RDF data models (Ontology, Class, User, etc.)
ontologies_api_client    # Ruby client used by the Web UI to call the API
ncbo_annotator           # Text annotation against ontologies
ncbo_ontology_recommender # Suggest relevant ontologies for a text
```

---

## 3. Repository Structure

The project lives in `/Desktop/earthportal/` and contains multiple sub-repositories:

```
earthportal/
├── ontologies_api/                    # REST API (Sinatra)
├── ontoportal_web_ui/                 # Web UI (Rails)
├── ontologies_linked_data/            # Core RDF data models (shared gem)
├── ontologies_api_ruby_client/        # Ruby HTTP client for the API
├── ncbo_cron/                         # Background job daemon
├── earthportal_deployment/            # Capistrano deployment scripts
├── earthportal_4store_to_virtuoso_migration/  # DB migration scripts (historical)
├── earthportal_server_guide/          # Server operations documentation
└── earthportal_stage/                 # Staging environment config
```

### Most Important Repositories

#### `ontologies_api/` — The REST API
```
ontologies_api/
├── controllers/           # 46 endpoint controllers (ontologies, classes, users, ...)
├── config/
│   ├── environments/
│   │   └── config.rb.sample   # All config variables documented here
│   ├── unicorn.rb             # Web server config
│   └── rack_attack.rb         # Rate limiting rules
├── helpers/               # Reusable API utilities
├── test/                  # Test suite (minitest)
├── bin/ontoportal         # Development CLI (start, test, run)
├── docker-compose.yml     # Full local stack definition
└── Gemfile
```

#### `ontoportal_web_ui/` — The Web Interface
```
ontoportal_web_ui/
├── app/
│   ├── controllers/       # Rails controllers
│   ├── models/            # Lightweight model wrappers
│   ├── views/             # Haml templates
│   ├── helpers/           # View helpers
│   ├── components/        # ViewComponent UI components (119+ items)
│   └── javascript/        # Stimulus controllers
├── config/                # Rails config, routes, environments
├── public/                # Static assets
├── docker-compose.yml
└── Gemfile
```

#### `ontologies_linked_data/` — Core Data Models
```
ontologies_linked_data/
├── lib/ontologies_linked_data/
│   ├── models/            # All RDF-backed models (Ontology, Class, User, ...)
│   ├── serializers/       # JSON-LD, RDF/XML, Turtle, NTriples output
│   ├── services/          # Diff, caching, PURL services
│   └── concerns/          # Security, validation, mappings
└── config/
    └── solr/              # Solr schema and core config
```

#### `ncbo_cron/` — Background Processor
```
ncbo_cron/
├── lib/ncbo_cron/
│   ├── ontology_submission_parser.rb  # Parses OWL/SKOS files
│   ├── metrics.rb                     # Computes ontology statistics
│   ├── mappings.rb                    # Cross-ontology mapping jobs
│   ├── index.rb                       # Solr indexing
│   └── ... (18 modules total)
└── bin/ncbo_cron                      # Daemon entry point
```

---

## 4. Local Development Setup

### Prerequisites

Install these on your machine before starting:

| Tool | Version | Notes |
|------|---------|-------|
| Docker Desktop | latest | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) |
| Ruby | 3.x | Use `rbenv` or `rvm` to manage versions |
| Node.js + Yarn | Yarn 1.22.22 | Required for Web UI assets |
| Git | any | — |

---

### First-time Setup (do this once)

Before starting daily development, you need to provision the system with an admin user and a starter ontology.

```bash
cd ontologies_api
./bin/ontoportal dev shotgun --provision-ontology
```

This will:
- Start all Docker services (4store, Solr, Redis, MGREP)
- Create an admin user
- Import the STY ontology from BioPortal
- Parse, index, and cache it

> You only need to run this once. After that, use the regular `dev` command below.

---

### Daily Development

#### API

```bash
cd ontologies_api
./bin/ontoportal dev
```

Available at: `http://localhost:9393`

#### Web UI

```bash
cd ontoportal_web_ui
./bin/ontoportal dev
```

Available at: `http://localhost:3000`

---

### Verify Everything Works

```bash
curl http://localhost:9393/ontologies
```

A JSON list of ontologies confirms the API is running and connected to the data store.

---

### Known Limitations in Dev

| Issue | Cause | Impact |
|-------|-------|--------|
| `mgrep` platform warning | MGREP image is `linux/amd64`, Apple Silicon is `arm64` | Text annotation won't work locally |
| Email sending fails | No SMTP configured in dev | Safe to ignore — expected behavior |

---

### Development Tips

- **Hot reload:** Both the API and Web UI watch for file changes automatically
- **Logs:** `tail -f log/development.log` in each app directory
- **Reset everything:** `./bin/ontoportal dev --reset-cache` clears Docker volumes and starts fresh

---

## 5. Key Concepts to Know

### Goo — The RDF ORM

**Goo** (Graph-Oriented Objects) is a custom Ruby gem that acts as an ORM for RDF, similar to ActiveRecord but for triplestores. Models defined in `ontologies_linked_data` use Goo to read/write data to 4store via SPARQL.

Example:
```ruby
# Like ActiveRecord but for RDF
ontology = LinkedData::Models::Ontology.find("STY").first
ontology.submissions.each { |s| puts s.name }
```

### API Key Authentication

The API uses API keys. Every request to the production API needs an `apikey` parameter or header. Users get keys when they register.

In development, there is a default admin key configured in `config.rb`.

### Interportal Federation

EarthPortal can federate with other ontology portals (AgroPortal, BioPortal, etc.). When you search in EarthPortal, it can optionally query other portals and merge results. This is configured via the `interportal_hash` in config.

---

## 6. Services & Ports

| Service | Port | What it does |
|---------|------|--------------|
| REST API (Sinatra) | `9393` | Main API — all endpoints |
| Web UI (Rails) | `3000` | User-facing web app |
| 4store SPARQL | `9000` | RDF triplestore + SPARQL endpoint |
| Apache Solr | `8983` | Search index for ontology terms |
| Redis | `6379` | Caching (multiple logical uses) |
| MGREP | `55555` | Text annotation dictionary service |
| MySQL | `3306` | Web UI sessions/users (dev only) |

---

## 7. Deployment

### Environments

| Environment | URL | SSH |
|------------|-----|-----|
| Production | `earthportal.eu` | `centos@earthportal.eu` |
| Staging | `stage.earthportal.eu` | `centos@stage.earthportal.eu` |

### Deploy a Component

From the `earthportal_deployment/` directory:

```bash
# Syntax
./deploy.sh <application> <environment>

# Examples
./deploy.sh UI production          # Deploy the Web UI to production
./deploy.sh API pre_production     # Deploy the API to staging
./deploy.sh CRON production        # Deploy the background processor

# Aliases
# UI       → ontoportal_web_ui
# API      → ontologies_api
# CRON     → ncbo_cron
```

Capistrano will:
1. SSH into the server
2. Pull the latest code from Git
3. Upload environment-specific config files from `projects_configs/`
4. Run bundle install
5. Restart the relevant service

### Config Files for Deployment

Per-environment configs live in:
```
earthportal_deployment/projects_configs/
├── ontoportal_web_ui/
│   ├── production/config/
│   └── pre_production/config/
├── ontologies_api/
│   ├── production/config/
│   └── pre_production/config/
└── ncbo_cron/
    ├── production/config/
    └── pre_production/config/
```

These are uploaded to the server automatically during deployment. **Never put secrets directly in Git.**

---

## 8. Production Infrastructure

### Servers

```
earthportal.eu (production)
├── Nginx (reverse proxy, SSL termination)
│   ├── → unicorn (API on :9393)
│   └── → puma/passenger (Web UI on :3000)
├── 4store (triplestore)
├── Solr (search)
├── Redis (cache)
├── MGREP (annotation)
└── ncbo_cron (background daemon)
```

### App Paths on Server

```
/srv/ontoportal/
├── ontologies_api/        # API app
├── ontoportal_web_ui/     # Web UI app
├── ncbo_cron/             # Background processor
└── data/
    ├── repository/        # Uploaded ontology files
    ├── reports/           # Analytics JSON
    └── mgrep/             # Annotation dictionary
```

### SSL / HTTPS

- Certificates managed by **Let's Encrypt / Certbot**
- Renewal config: `/etc/letsencrypt/renewal/`
- Nginx config: `/etc/nginx/conf.d/`
- Cert files: `/etc/letsencrypt/live/<domain>/fullchain.pem`

### Common Server Commands

```bash
# SSH into production
ssh centos@earthportal.eu

# Check status of all services
sudo opstatus

# Restart everything
sudo oprestart

# Restart just the API
sudo systemctl restart unicorn

# Reload Nginx (e.g., after cert renewal)
sudo systemctl reload nginx

# Watch API logs
tail -f /srv/ontoportal/ontologies_api/log/production.log

# Watch Web UI logs
tail -f /srv/ontoportal/ontoportal_web_ui/log/production.log

# Check Nginx config
sudo nginx -t
sudo nginx -T
```

---

## 9. Common Tasks & Commands

### Clear the HTTP cache (API)
```bash
cd ontologies_api
bundle exec rake cache:clear:production
```

### Restart the background processor
```bash
ssh centos@earthportal.eu
sudo systemctl restart ncbo_cron
```

### Manually trigger an ontology parse
```bash
# Via the API endpoint (admin required)
curl -X PUT "http://localhost:9393/ontologies/STY/submissions/1?apikey=ADMIN_KEY&action=process"
```

### Add a new API endpoint

1. Create a controller in `ontologies_api/controllers/`
2. Register the route in the controller using Sinatra DSL:
   ```ruby
   get "/my_resource" do
     # ...
   end
   ```
3. Write tests in `test/controllers/`
4. The route is auto-loaded — no central routes file needed

### Add a new page to the Web UI

1. Create controller action in `app/controllers/`
2. Add route in `config/routes.rb`
3. Create Haml view in `app/views/`
4. Add Stimulus JS controller in `app/javascript/controllers/` if needed

### Query 4store SPARQL directly

```bash
# Query via curl
curl -G http://localhost:9000/sparql/ \
  --data-urlencode "query=SELECT * WHERE { ?s ?p ?o } LIMIT 10" \
  -H "Accept: application/json"
```

---


*Document prepared for EarthPortal intern onboarding — March 2026.*