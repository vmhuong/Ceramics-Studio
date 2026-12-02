# Ceramic Studio — E-Commerce & Workshop Booking Platform

A containerized **E-Commerce & Workshop Booking** web application built on **WordPress + WooCommerce**, featuring custom **VietQR** payment & bank webhook automation, timed workshop slot reservations, transactional SMTP emails, **Redis** object caching, **Docker** multi-service orchestration, and **GitHub Actions CI/CD**.

> **Note for Technical Reviewers / Recruiters:**  
> Because the PHP runtime image (`php:8.1-fpm-alpine`) mounts the repository directly without bundling WordPress core, standard WordPress core files are included for one-command Docker deployment. **All custom application logic, infrastructure, and automation code** are located in:
> - [`wp-content/themes/hello-elementor-child/`](wp-content/themes/hello-elementor-child/) — Custom PHP backend modules, REST API endpoints, WooCommerce hooks, and frontend JS/CSS
> - [`.docker/`](.docker/) — Custom `Dockerfile` & tuned configs for Nginx, PHP-FPM (`OPcache` + `redis`), MariaDB, and Redis
> - [`.github/workflows/`](.github/workflows/) — Automated CI checks and production CD pipeline
> - [`scripts/`](scripts/) — Database backup (`backup-db.sh`) and Docker management scripts

---

## System Architecture

```text
                    ┌──────────────────────────────┐
                    │   Clients / SePay Webhook    │
                    └──────────────┬───────────────┘
                                   │ HTTP / HTTPS
                                   ▼
                    ┌──────────────────────────────┐
                    │       Nginx (Reverse Proxy)  │
                    │  Static Cache & FastCGI Pass │
                    └──────────────┬───────────────┘
                                   │ :9000
                                   ▼
┌─────────────────────────────────────────────────────────────────────┐
│                 PHP 8.1-FPM (OPcache + phpredis)                    │
│  • Custom VietQR Gateway & REST Webhook (/wp-json/sepay/v1/webhook) │
│  • Workshop Slot Reservation & 10-min Auto-Release Scheduler        │
│  • Event-driven Transactional SMTP Email Dispatcher                 │
└──────────────┬───────────────────────────────────┬──────────────────┘
               │                                   │
               ▼                                   ▼
   ┌───────────────────────┐           ┌───────────────────────┐
   │   MariaDB Database    │           │   Redis Object Cache  │
   └───────────────────────┘           └───────────────────────┘
```

---

## Engineering Highlights

### 1. Automated VietQR Payment Gateway & Bank Webhook
* **Custom Gateway** ([`class-wc-gateway-vietqr.php`](wp-content/themes/hello-elementor-child/inc/class-wc-gateway-vietqr.php)): Generates dynamic VietQR payment codes with exact order amounts and transfer memos, holding unpaid orders in `on-hold` / `pending` state instead of prematurely confirming them.
* **Webhook Listener** ([`class-wc-vietqr-webhook.php`](wp-content/themes/hello-elementor-child/inc/class-wc-vietqr-webhook.php)): Exposes REST endpoints (`/wp-json/sepay/v1/webhook` & `/wp-json/bv-vietqr/v1/webhook`) compatible with SePay/Casso payloads:
  * Authenticates requests via `Authorization: Bearer` / `X-API-Key` using timing-safe `hash_equals()`.
  * Parses order IDs from bank transfer memos, validates transfer amounts against order totals, and automatically transitions orders to `processing` (physical goods) or `completed` (virtual workshop tickets).

### 2. Workshop Scheduling & Timed Slot Reservation
* **Booking & Seat Management** ([`workshop-booking.php`](wp-content/themes/hello-elementor-child/inc/workshop-booking.php), [`admin-workshop-schedule.php`](wp-content/themes/hello-elementor-child/inc/admin-workshop-schedule.php)): Tracks available capacity per date and time slot, plus an admin schedule dashboard.
* **Auto-Release Unpaid Reservations**: Reserves seats immediately when a QR checkout is initiated and schedules a background event (`wp_schedule_single_event` + cron sweep) to automatically release seats if a `pending` workshop order remains unpaid after **10 minutes**.

### 3. Event-Driven Transactional Emails
* **Payment-Aware Notifications** ([`emails.php`](wp-content/themes/hello-elementor-child/inc/emails.php)):
  * Suppresses shop admin `new_order` alerts while a VietQR order is still unpaid (`on-hold`), preventing false order notifications.
  * Sends the customer a **Waiting for Payment** email upon checkout, and dispatches **Payment Confirmed** (customer) + **New Order** (admin) emails only after the bank webhook confirms payment.
  * Renders distinct branded HTML templates for **Ceramic Product Orders** vs. **Workshop Tickets**.

### 4. Containerized Infrastructure, Performance & CI/CD
* **Docker & Production Hardening** ([`docker-compose.yml`](docker-compose.yml), [`docker-compose.prod.yml`](docker-compose.prod.yml)): Separates development tools (`phpMyAdmin`) from production overrides, enforces container resource limits & healthchecks, and keeps secrets out of Git (`.env.example`).
* **Performance Tuning** ([`performance.php`](wp-content/themes/hello-elementor-child/inc/performance.php)): Combines **Redis Object Cache**, **PHP OPcache**, and `filemtime()` asset cache-busting across theme stylesheets and scripts.
* **CI/CD Pipelines**:
  * **CI** ([`ci.yml`](.github/workflows/ci.yml)): Runs on every push/PR to lint all child-theme PHP files (`php -l`), validate `scripts/backup-db.sh` (`bash -n`), verify both Dev & Prod Docker Compose configs, and test-build the `wordpress` and `nginx` images.
  * **CD** ([`deploy.yml`](.github/workflows/deploy.yml)): Gated production deployment via SSH that runs `./scripts/backup-db.sh` before pulling updates and recreating containers with `docker-compose.prod.yml`.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & CMS** | PHP 8.1 (FPM + OPcache), WordPress, WooCommerce, Custom REST API |
| **Frontend** | HTML5, CSS3, Vanilla JS / jQuery (AJAX Cart, Shopping Panels, Responsive UI) |
| **Database & Cache** | MariaDB, Redis (Object Cache) |
| **Web Server & Containers** | Nginx, Docker, Docker Compose (Dev & Production profiles) |
| **Integrations** | VietQR API, SePay Bank Webhook, SMTP (`FluentSMTP`) |
| **CI/CD & Tooling** | GitHub Actions, Bash Backup Scripts, Makefile |

---

## Custom Code Map

```text
├── .docker/
│   ├── nginx/                       # Nginx Dockerfile & virtual host config
│   ├── php/                         # PHP 8.1-FPM Dockerfile, local.ini, www.conf
│   ├── mariadb/                     # MariaDB custom config
│   └── redis/                       # Redis cache configuration
├── .github/workflows/
│   ├── ci.yml                       # Automated PHP/Bash lint & Docker build CI
│   └── deploy.yml                   # Gated SSH deployment to Production VPS
├── scripts/
│   ├── backup-db.sh                 # Automated MariaDB dump & rotation script
│   └── docker.ps1                   # Windows PowerShell helper script
├── wp-content/themes/hello-elementor-child/
│   ├── inc/
│   │   ├── class-wc-gateway-vietqr.php    # Custom VietQR payment gateway
│   │   ├── class-wc-vietqr-webhook.php    # REST webhook handler for SePay/Casso
│   │   ├── workshop-booking.php           # Booking flow & 10-min auto-release
│   │   ├── admin-workshop-schedule.php    # Admin workshop capacity & schedule UI
│   │   ├── emails.php                     # Transactional email routing & templates
│   │   ├── commerce.php                   # WooCommerce cart/checkout customizations
│   │   ├── shopping-panels.php            # Slide-over cart & quick-shop panels
│   │   ├── product-detail.php             # Product gallery, variations & UI hooks
│   │   └── performance.php                # Asset optimization & caching tweaks
│   └── assets/                            # Custom CSS & JS (filemtime versioned)
├── docker-compose.yml               # Local development stack
├── docker-compose.prod.yml          # Production override (hardened ports & services)
├── Makefile                         # Shortcut commands (make up, down, logs, etc.)
└── .env.example                     # Environment variable template
```

---

## Quick Start (Local Development)

1. **Create environment configuration:**
   ```bash
   cp .env.example .env
   ```
2. **Build and start all containers:**
   ```bash
   docker compose up -d --build
   # Or using Make:
   make up
   ```
3. **Verify running services:**
   ```bash
   docker compose ps
   ```
   * Website: `http://localhost:8080`
   * phpMyAdmin *(Dev only)*: `http://localhost:8081`
