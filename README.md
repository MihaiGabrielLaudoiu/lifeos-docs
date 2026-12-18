# LifeOS — Personal Life Management System (Documentation)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20.svg)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4.svg)](https://php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1.svg)](https://mysql.com)

**Documentation only** — this repository contains docs, architecture diagrams, and sanitized deployment configs for the LifeOS service running on the home lab server. The actual application is a third-party Laravel app (Edris Ranjbar / LifeOS).

---

## 🎯 What is LifeOS?

**LifeOS** is a self-hosted **personal life management system** (Laravel + Apache + MySQL) accessible via browser at port 8095. It provides:

- **Notes & knowledge base** — Markdown notes with tags, search, and linking
- **Tasks & habits** — Recurring tasks, habit tracking, streaks
- **Calendar & events** — Full calendar with reminders
- **Contacts & CRM** — People, relationships, interaction logs
- **Finance tracking** — Accounts, transactions, budgets, reports
- **Health & fitness** — Weight, exercise, sleep, vitals logging
- **Weather widget** — Location-based weather (configurable)
- **API access** — REST API with token auth for integrations
- **Attachments** — File uploads stored in persistent volume

> ⚠️ **This repo is documentation only.** The actual service runs as Docker containers (`lifeos` custom image + `mysql:8.4`) on the home lab server. Source code for LifeOS itself is upstream (Edris Ranjbar, MIT licensed).

---

## 🏗 Architecture

```mermaid
flowchart LR
    subgraph Browser["🌐 Browser"]
        UI["LifeOS Web UI\nPort 8095 (Apache)"]
    end

    subgraph App["⚡ lifeos-app (PHP 8.3 + Apache)"]
        LARAVEL["Laravel 10 Application\n/public → Apache DocumentRoot"]
        CONFIG["config.php (runtime config)\n.env via docker-compose"]
        STORAGE["/data/attachments\n(file uploads)"]
        CACHE["Laravel cache/sessions\n/bootstrap/cache\n/storage/framework"]
    end

    subgraph DB["🗄 lifeos-db (MySQL 8.4)"]
        MYSQL[("lifeos database\nusers, notes, tasks,\nfinance, health, etc.")]
    end

    subgraph Secrets["🔐 Secrets (env vars)"]
        ENV[".env file\nDB passwords\nAPP_KEY\nAPI tokens\nWeather coords"]
    end

    subgraph Volumes["💾 Persistent Volumes"]
        VOL_DB[("mysql volume\n/var/lib/mysql")]
        VOL_ATT[("attachments volume\n/data/attachments")]
    end

    UI --> LARAVEL
    LARAVEL --> CONFIG
    LARAVEL --> STORAGE
    LARAVEL --> CACHE
    LARAVEL --> MYSQL
    LARAVEL --> ENV
    MYSQL --> VOL_DB
    STORAGE --> VOL_ATT
```

**Data flow:**
1. Browser → `http://192.0.2.10:8095` → Apache (port 80 in container)
2. Apache serves Laravel `public/` directory → `index.php` bootstraps app
3. Laravel connects to MySQL (`lifeos-db:3306`) via env vars
4. File uploads stored in `/data/attachments` (bind mount → `attachments` volume)
5. Sessions/cache in Laravel `storage/` and `bootstrap/cache` (writable by www-data)
6. Weather widget fetches external API using configured coordinates

---

## 📦 Tech Stack (from docker-compose)

| Layer | Technology | Purpose |
|-------|------------|---------|
| **Web Framework** | Laravel 10 (PHP 8.3) | MVC application |
| **Web Server** | Apache 2.4 (mod_rewrite, headers) | Static + PHP handler |
| **Database** | MySQL 8.4 | Relational storage |
| **Container Runtime** | Docker Compose | Multi-container orchestration |
| **Auth** | Laravel built-in + API token | Session + token auth |
| **File Storage** | Local volume (`attachments`) | User uploads |
| **Weather** | External API (configurable lat/long) | Dashboard widget |
| **Timezone** | Configurable (default Asia/Tehran) | Server time |
| **License (upstream)** | **MIT** (LifeOS by Edris Ranjbar) | Permissive |
| **License (this docs)** | **AGPL-3.0** | Copyleft for network use |

---

## 🚀 Deployment (sanitized)

### docker-compose.example.yml

```yaml
# LifeOS on Laravel + Apache with MySQL
# cp .env.example .env   (then set passwords and sign-in)
# docker compose up -d
# Open http://SERVER_IP:8095

services:
  app:
    build: .
    image: lifeos
    restart: unless-stopped
    ports:
      - "${LIFEOS_PORT:-8095}:80"
    environment:
      LIFEOS_DB_HOST: db
      LIFEOS_DB_NAME: lifeos
      LIFEOS_DB_USER: lifeos
      LIFEOS_DB_PASSWORD: ${LIFEOS_DB_PASSWORD:?}
      LIFEOS_USERNAME: ${LIFEOS_USERNAME:-}
      LIFEOS_PASSWORD: ${LIFEOS_PASSWORD:-}
      LIFEOS_API_USER_ID: ${LIFEOS_API_USER_ID:-1}
      LIFEOS_API_ALLOW_SECRET_NOTES: ${LIFEOS_API_ALLOW_SECRET_NOTES:-false}
      LIFEOS_API_TOKEN: ${LIFEOS_API_TOKEN:-}
      APP_KEY: ${LIFEOS_APP_KEY:-}
      LIFEOS_TRUSTED_PROXIES: ${LIFEOS_TRUSTED_PROXIES:-}
      LIFEOS_SECRET_KEY: ${LIFEOS_SECRET_KEY:-}
      LIFEOS_TRUST_PROXY: ${LIFEOS_TRUST_PROXY:-false}
      LIFEOS_TIMEZONE: ${LIFEOS_TIMEZONE:-Europe/Madrid}
      LIFEOS_WEATHER_LATITUDE: ${LIFEOS_WEATHER_LATITUDE:-40.4168}
      LIFEOS_WEATHER_LONGITUDE: ${LIFEOS_WEATHER_LONGITUDE:--3.7038}
      LIFEOS_WEATHER_LOCATION: ${LIFEOS_WEATHER_LOCATION:-Madrid}
      TZ: ${LIFEOS_TIMEZONE:-Europe/Madrid}
    volumes:
      - attachments:/data/attachments
    depends_on:
      db:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "php -r \"exit(@file_get_contents('http://localhost/login.php') === false ? 1 : 0);\""]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 15s

  db:
    image: mysql:8.4
    restart: unless-stopped
    environment:
      MYSQL_DATABASE: lifeos
      MYSQL_USER: lifeos
      MYSQL_PASSWORD: ${LIFEOS_DB_PASSWORD:?}
      MYSQL_ROOT_PASSWORD: ${LIFEOS_DB_ROOT_PASSWORD:?}
    volumes:
      - mysql:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u lifeos -p\"$$MYSQL_PASSWORD\" --silent"]
      interval: 5s
      timeout: 5s
      retries: 30

volumes:
  mysql:
  attachments:
```

### .env.example

```bash
# Required - Database
LIFEOS_DB_PASSWORD=your-secure-db-password
LIFEOS_DB_ROOT_PASSWORD=your-secure-root-password

# Required - Application
LIFEOS_APP_KEY=base64:your-32-char-app-key-here
LIFEOS_SECRET_KEY=your-secret-key-for-encryption

# Optional - Initial admin user (only used on first setup)
LIFEOS_USERNAME=your-username
LIFEOS_PASSWORD=your-secure-password

# Optional - API access
LIFEOS_API_USER_ID=1
LIFEOS_API_TOKEN=your-api-token-for-integrations
LIFEOS_API_ALLOW_SECRET_NOTES=false

# Optional - Proxy/Network
LIFEOS_TRUSTED_PROXIES=192.0.2.11/16,192.0.2.12/8
LIFEOS_TRUST_PROXY=false

# Optional - Localization
LIFEOS_TIMEZONE=Europe/Madrid
LIFEOS_WEATHER_LATITUDE=40.4168
LIFEOS_WEATHER_LONGITUDE=-3.7038
LIFEOS_WEATHER_LOCATION=Madrid

# Optional - Port
LIFEOS_PORT=8095
```

### Dockerfile (multi-stage)

```dockerfile
# LifeOS on Laravel + Apache
FROM composer:2 AS composer-bin
FROM php:8.3-apache

RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/* \
    && docker-php-ext-install pdo_mysql \
    && a2enmod rewrite headers

ENV APP_DIR=/var/www/lifeos APP_ENV=production APP_DEBUG=false
WORKDIR ${APP_DIR}

COPY --from=composer-bin /usr/bin/composer /usr/local/bin/composer
COPY laravel/composer.json laravel/composer.lock ./laravel/
RUN COMPOSER_ALLOW_SUPERUSER=1 composer install --working-dir=laravel --no-dev --no-interaction --prefer-dist --no-scripts --no-autoloader

COPY . .
COPY docker/config.php ./config.php

RUN COMPOSER_ALLOW_SUPERUSER=1 composer dump-autoload --working-dir=laravel --no-dev --optimize --no-interaction \
    && composer check-platform-reqs --working-dir=laravel --no-dev \
    && sed -ri "s#/var/www/html#${APP_DIR}/laravel/public#g" /etc/apache2/sites-available/000-default.conf \
    && printf '<Directory %s/laravel/public>\n    AllowOverride All\n    Require all granted\n</Directory>\nServerName localhost\n' "${APP_DIR}" > /etc/apache2/conf-available/lifeos.conf \
    && a2enconf lifeos \
    && mkdir -p /data/attachments laravel/bootstrap/cache laravel/storage/framework/cache laravel/storage/framework/sessions laravel/storage/framework/views laravel/storage/logs \
    && chown -R www-data:www-data /data/attachments laravel/bootstrap/cache laravel/storage \
    && ln -s /data/attachments "/var/www/.lifeos-files-$(php -r 'echo substr(hash(\"sha256\", getenv(\"APP_DIR\")), 0, 12);')"

VOLUME ["/data/attachments"]
EXPOSE 80
```

### Deploy on Home Lab

```bash
# 1. Clone & configure
git clone https://github.com/MihaiGabrielLaudoiu/lifeos-docs.git
cd lifeos-docs
cp .env.example .env
# Edit .env with your passwords, APP_KEY, API tokens, weather location

# 2. Build image (requires upstream LifeOS source in ./laravel/)
# Note: This docs repo doesn't include the Laravel source code.
# You need the upstream LifeOS repo to build the image.
# docker compose build

# 3. Launch (if image exists)
docker compose up -d

# 4. Access at http://SERVER_IP:8095
# First visit: sign up with LIFEOS_USERNAME / LIFEOS_PASSWORD from .env
```

> **Note:** The actual Laravel source code (`laravel/` directory) is not included in this documentation repo. You need to obtain it from the upstream LifeOS repository (Edris Ranjbar) to build the Docker image.

---

## 🖼 Screenshots (from production server)

| LifeOS Dashboard — Main View |
|:----------------------------:|
| ![LifeOS Dashboard](docs/screenshots/lifeos-dashboard.png) |

> Captured at 1440×900 from live server (port 8095). See `docs/screenshots/` for full-size PNG.

---

## 🔒 Security Notes

- **Secrets in `.env` only** — DB passwords, APP_KEY, API tokens never in code
- **MySQL on internal network** — only accessible from `app` container
- **Non-root user** — Apache runs as `www-data`, Laravel storage writable by www-data
- **Health checks** — both app and DB have healthchecks for orchestration
- **Trusted proxies** — configurable via `LIFEOS_TRUSTED_PROXIES` for reverse proxy setups
- **API token auth** — optional token for programmatic access (`LIFEOS_API_TOKEN`)
- **Secret notes** — optional encryption for sensitive notes (`LIFEOS_API_ALLOW_SECRET_NOTES`)
- **AGPL-3.0** — this documentation; upstream LifeOS is MIT licensed

---

## 📁 Repository Structure

```
lifeos-docs/
├── docker-compose.example.yml    # Sanitized compose (use with .env)
├── .env.example                  # Placeholders only
├── Dockerfile                    # Multi-stage build (reference)
├── docs/
│   └── screenshots/
│       └── lifeos-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # This file (EN)
└── README.es.md                  # Spanish version
```

---

## 📄 License

**GNU Affero General Public License v3.0 (AGPL-3.0)** — for this documentation.

See [LICENSE](LICENSE) for full text. The LifeOS application itself (Edris Ranjbar) is licensed under **MIT**.

---

## 👤 Contact

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origin & Configuration on This PC

- **Server:** 192.0.2.10 (home lab Ubuntu 24.04)
- **Port:** 8095 (mapped from container port 80)
- **Database:** MySQL 8.4 in `lifeos-db` container, persistent `mysql` volume
- **Attachments:** Docker volume `attachments` → `/data/attachments` in container
- **Timezone:** Europe/Madrid (configured via `LIFEOS_TIMEZONE`)
- **Weather:** Madrid coordinates (40.4168, -3.7038) via `LIFEOS_WEATHER_*`
- **Reverse proxy:** Direct port access (no nginx in front on this setup)
- **Started:** December 2026 (deployed via docker-compose in `~/docker/lifeos/`)
- **Upstream:** LifeOS by Edris Ranjbar (MIT license)

**Purpose on this server:** Personal life management dashboard — notes, tasks, habits, calendar, contacts, finance, health tracking, all self-hosted with full data ownership.

---

## Selector

[English](README.md) | [Español](README.es.md)
