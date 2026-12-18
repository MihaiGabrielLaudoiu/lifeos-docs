# LifeOS — Sistema de Gestión Personal (Documentación)

[English](README.md) | [Español](README.es.md)

[![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)](https://docker.com)
[![Laravel](https://img.shields.io/badge/Laravel-10.x-FF2D20.svg)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-8.3-777BB4.svg)](https://php.net)
[![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1.svg)](https://mysql.com)

**Solo documentación** — este repositorio contiene docs, diagramas de arquitectura, y configs de despliegue sanitizadas para el servicio LifeOS que corre en el servidor home lab. La aplicación real es una app Laravel de terceros (Edris Ranjbar / LifeOS).

---

## 🎯 Qué es LifeOS

**LifeOS** es un **sistema de gestión personal auto-hospedado** (Laravel + Apache + MySQL) accesible via navegador en el puerto 8095. Proporciona:

- **Notas y base de conocimiento** — Notas Markdown con etiquetas, búsqueda y enlaces
- **Tareas y hábitos** — Tareas recurrentes, seguimiento de hábitos, rachas
- **Calendario y eventos** — Calendario completo con recordatorios
- **Contactos y CRM** — Personas, relaciones, registro de interacciones
- **Seguimiento financiero** — Cuentas, transacciones, presupuestos, informes
- **Salud y fitness** — Peso, ejercicio, sueño, registro de signos vitales
- **Widget meteorológico** — Tiempo basado en ubicación (configurable)
- **Acceso API** — REST API con autenticación por token para integraciones
- **Adjuntos** — Subida de archivos almacenados en volumen persistente

> ⚠️ **Este repo es solo documentación.** El servicio real corre como contenedores Docker (`lifeos` imagen custom + `mysql:8.4`) en el servidor home lab. El código fuente de LifeOS es upstream (Edris Ranjbar, licencia MIT).

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    subgraph Browser["🌐 Navegador"]
        UI["LifeOS Web UI\nPuerto 8095 (Apache)"]
    end

    subgraph App["⚡ lifeos-app (PHP 8.3 + Apache)"]
        LARAVEL["Laravel 10 Application\n/public → Apache DocumentRoot"]
        CONFIG["config.php (config runtime)\n.env via docker-compose"]
        STORAGE["/data/attachments\n(subida de archivos)"]
        CACHE["Laravel cache/sesiones\n/bootstrap/cache\n/storage/framework"]
    end

    subgraph DB["🗄 lifeos-db (MySQL 8.4)"]
        MYSQL[("base de datos lifeos\nusuarios, notas, tareas,\nfinanzas, salud, etc.")]
    end

    subgraph Secrets["🔐 Secretos (env vars)"]
        ENV[".env file\nPasswords DB\nAPP_KEY\nAPI tokens\nCoords tiempo"]
    end

    subgraph Volumes["💾 Volúmenes Persistentes"]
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

**Flujo de datos:**
1. Navegador → `http://192.0.2.10:8095` → Apache (puerto 80 en contenedor)
2. Apache sirve directorio `public/` de Laravel → `index.php` arranca la app
3. Laravel conecta a MySQL (`lifeos-db:3306`) via env vars
4. Subidas de archivos se guardan en `/data/attachments` (bind mount → volumen `attachments`)
5. Sesiones/cache en `storage/` y `bootstrap/cache` de Laravel (escribibles por www-data)
6. Widget meteorológico consulta API externa usando coordenadas configuradas

---

## 📦 Stack Tecnológico (desde docker-compose)

| Capa | Tecnología | Propósito |
|------|------------|-----------|
| **Framework Web** | Laravel 10 (PHP 8.3) | Aplicación MVC |
| **Servidor Web** | Apache 2.4 (mod_rewrite, headers) | Estáticos + handler PHP |
| **Base de Datos** | MySQL 8.4 | Almacenamiento relacional |
| **Runtime Contenedor** | Docker Compose | Orquestación multi-contenedor |
| **Auth** | Laravel built-in + API token | Sesión + auth por token |
| **Almacenamiento Archivos** | Volumen local (`attachments`) | Subidas de usuario |
| **Tiempo** | API externa (lat/long configurable) | Widget dashboard |
| **Zona Horaria** | Configurable (default Asia/Tehran) | Hora servidor |
| **Licencia (upstream)** | **MIT** (LifeOS by Edris Ranjbar) | Permisiva |
| **Licencia (esta docs)** | **AGPL-3.0** | Copyleft para uso en red |

---

## 🚀 Despliegue (sanitizado)

### docker-compose.example.yml

```yaml
# LifeOS en Laravel + Apache con MySQL
# cp .env.example .env   (luego configurar passwords y sign-in)
# docker compose up -d
# Abrir http://SERVER_IP:8095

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
# Requeridos - Base de Datos
LIFEOS_DB_PASSWORD=your-secure-db-password
LIFEOS_DB_ROOT_PASSWORD=your-secure-root-password

# Requeridos - Aplicación
LIFEOS_APP_KEY=base64:your-32-char-app-key-here
LIFEOS_SECRET_KEY=your-secret-key-for-encryption

# Opcional - Usuario admin inicial (solo en primer setup)
LIFEOS_USERNAME=your-username
LIFEOS_PASSWORD=your-secure-password

# Opcional - Acceso API
LIFEOS_API_USER_ID=1
LIFEOS_API_TOKEN=your-api-token-for-integrations
LIFEOS_API_ALLOW_SECRET_NOTES=false

# Opcional - Proxy/Red
LIFEOS_TRUSTED_PROXIES=192.0.2.11/16,192.0.2.12/8
LIFEOS_TRUST_PROXY=false

# Opcional - Localización
LIFEOS_TIMEZONE=Europe/Madrid
LIFEOS_WEATHER_LATITUDE=40.4168
LIFEOS_WEATHER_LONGITUDE=-3.7038
LIFEOS_WEATHER_LOCATION=Madrid

# Opcional - Puerto
LIFEOS_PORT=8095
```

### Dockerfile (multi-stage)

```dockerfile
# LifeOS en Laravel + Apache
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
    && chown -R www-data:www-data /data/attachments laravel/bootstrap/cache laravel.storage \
    && ln -s /data/attachments "/var/www/.lifeos-files-$(php -r 'echo substr(hash(\"sha256\", getenv(\"APP_DIR\")), 0, 12);')"

VOLUME ["/data/attachments"]
EXPOSE 80
```

### Desplegar en Home Lab

```bash
# 1. Clonar y configurar
git clone https://github.com/MihaiGabrielLaudoiu/lifeos-docs.git
cd lifeos-docs
cp .env.example .env
# Editar .env con tus passwords, APP_KEY, API tokens, ubicación tiempo

# 2. Build imagen (requiere source LifeOS upstream en ./laravel/)
# Nota: Este repo de docs NO incluye el código fuente Laravel.
# Necesitas el repo upstream de LifeOS para construir la imagen.
# docker compose build

# 3. Lanzar (si imagen existe)
docker compose up -d

# 4. Acceder en http://SERVER_IP:8095
# Primera visita: registrarse con LIFEOS_USERNAME / LIFEOS_PASSWORD del .env
```

> **Nota:** El código fuente Laravel real (`directorio laravel/`) no está incluido en este repo de documentación. Necesitas obtenerlo del repositorio upstream de LifeOS (Edris Ranjbar) para construir la imagen Docker.

---

## 🖼 Capturas (desde servidor en producción)

| LifeOS Dashboard — Vista Principal |
|:----------------------------------:|
| ![LifeOS Dashboard](docs/screenshots/lifeos-dashboard.png) |

> Capturada a 1440×900 desde servidor real (puerto 8095). Ver `docs/screenshots/` para PNG a tamaño completo.

---

## 🔒 Notas de Seguridad

- **Secretos solo en `.env`** — Passwords DB, APP_KEY, API tokens nunca en código
- **MySQL en red interna** — solo accesible desde contenedor `app`
- **Usuario no-root** — Apache corre como `www-data`, storage de Laravel escribible por www-data
- **Health checks** — tanto app como DB tienen healthchecks para orquestación
- **Proxies de confianza** — configurable via `LIFEOS_TRUSTED_PROXIES` para setups con proxy reverso
- **Auth por token API** — token opcional para acceso programático (`LIFEOS_API_TOKEN`)
- **Notas secretas** — encriptación opcional para notas sensibles (`LIFEOS_API_ALLOW_SECRET_NOTES`)
- **AGPL-3.0** — esta documentación; LifeOS upstream es MIT

---

## 📁 Estructura del Repositorio

```
lifeos-docs/
├── docker-compose.example.yml    # Compose sanitizado (usar con .env)
├── .env.example                  # Solo placeholders
├── Dockerfile                    # Build multi-stage (referencia)
├── docs/
│   └── screenshots/
│       └── lifeos-dashboard.png
├── LICENSE                       # AGPL-3.0
├── README.md                     # Este archivo (EN)
└── README.es.md                  # Versión en español
```

---

## 📄 Licencia

**GNU Affero General Public License v3.0 (AGPL-3.0)** — para esta documentación.

Ver [LICENSE](LICENSE) para texto completo. La aplicación LifeOS (Edris Ranjbar) está licenciada bajo **MIT**.

---

## 👤 Contacto

Mihai Gabriel Laudoiu — github.com/MihaiGabrielLaudoiu

---

## 📅 Origen y Configuración en Este PC

- **Servidor:** 192.0.2.10 (home lab Ubuntu 24.04)
- **Puerto:** 8095 (mapeado desde puerto 80 del contenedor)
- **Base de Datos:** MySQL 8.4 en contenedor `lifeos-db`, volumen persistente `mysql`
- **Adjuntos:** Volumen Docker `attachments` → `/data/attachments` en contenedor
- **Zona Horaria:** Europe/Madrid (configurado via `LIFEOS_TIMEZONE`)
- **Tiempo:** Coordenadas Madrid (40.4168, -3.7038) via `LIFEOS_WEATHER_*`
- **Proxy reverso:** Acceso directo a puerto (sin nginx delante en este setup)
- **Inicio:** Diciembre 2026 (desplegado via docker-compose en `~/docker/lifeos/`)
- **Upstream:** LifeOS by Edris Ranjbar (licencia MIT)

**Propósito en este servidor:** Dashboard personal de gestión de vida — notas, tareas, hábitos, calendario, contactos, finanzas, seguimiento de salud, todo auto-hospedado con propiedad total de datos.

---

## Selector

[English](README.md) | [Español](README.es.md)
