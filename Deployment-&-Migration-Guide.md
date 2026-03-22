Complete step-by-step instructions for deploying the full PluginInsight stack on a fresh
Debian/Ubuntu server. Every command is copy-paste ready. Replace the values inside `<...>`
angle brackets with your own.

---

## Table of contents

1. [System requirements](#1-system-requirements)
2. [System user and directory layout](#2-system-user-and-directory-layout)
3. [MariaDB — database and user](#3-mariadb--database-and-user)
4. [RabbitMQ — broker, exchange, and queues](#4-rabbitmq--broker-exchange-and-queues)
5. [Shared configuration files](#5-shared-configuration-files)
6. [PHP-FPM pool](#6-php-fpm-pool)
7. [Angie (nginx fork) — virtual hosts](#7-angie-nginx-fork--virtual-hosts)
8. [TLS certificates (Let's Encrypt)](#8-tls-certificates-lets-encrypt)
9. [Frontend — www.plugininsight.com](#9-frontend--wwwplugininsightcom)
10. [Upload API — api.plugininsight.com](#10-upload-api--apiplugininsightcom)
11. [Cron scripts and systemd timers](#11-cron-scripts-and-systemd-timers)
12. [Analysis runners](#12-analysis-runners)
13. [First-run verification](#13-first-run-verification)
14. [Maintenance reference](#14-maintenance-reference)

---

## 1. System requirements

| Component | Minimum version |
|---|---|
| OS | Debian 12 / Ubuntu 22.04 LTS |
| PHP | 8.4 (php8.4-fpm, php8.4-cli, php8.4-mysql, php8.4-curl, php8.4-zip, php8.4-mbstring, php8.4-amqp) |
| MariaDB | 11.4+ |
| RabbitMQ | 3.12+ with management plugin |
| Angie | 1.5+ (nginx fork; standard nginx ≥ 1.24 also works) |
| Certbot | latest (for Let's Encrypt TLS) |
| Disk | ≥ 20 GB free under `/webs/plugininsight/extracted/` (plugin ZIPs) |

Install PHP extensions:

```bash
apt install php8.4-fpm php8.4-cli php8.4-mysql php8.4-curl \
            php8.4-zip php8.4-mbstring php8.4-amqp
```

---

## 2. System user and directory layout

All processes run as a dedicated low-privilege user.

```bash
# Create the system user (no login shell, no home directory)
useradd --system --no-create-home --shell /usr/sbin/nologin plugininsight

# Create the base directory tree
mkdir -p /webs/plugininsight/{www.plugininsight.com,api.plugininsight.com,crons,runners,logs,extracted,zipfiles}

# Set ownership — web server + PHP-FPM run as plugininsight
chown -R plugininsight:plugininsight /webs/plugininsight

# Restrictive permissions on the base path
chmod 750 /webs/plugininsight
chmod 755 /webs/plugininsight/{www.plugininsight.com,api.plugininsight.com,crons,runners}
chmod 755 /webs/plugininsight/{logs,extracted,zipfiles}
```

### Directory map

```
/webs/plugininsight/
├── www.plugininsight.com/   # Frontend (PHP + Bootstrap 5)
├── api.plugininsight.com/   # Upload API (JSON)
├── crons/                   # Data ingestion CLI scripts
├── runners/                 # Analysis runner daemons (one sub-dir each)
├── extracted/               # Plugin ZIPs extracted for analysis (auto-cleaned)
├── zipfiles/                # Raw ZIPs from API uploads ({uuid}.zip)
├── logs/                    # All application logs
├── dbcon.php                # Shared DB connection — edit credentials here
├── secrets.php              # Shared secrets (APP_SECRET, MAIL_FROM, APP_URL)
└── rabbitmq.php             # RabbitMQ connection constants (symlink or copy from crons/)
```

---

## 3. MariaDB — database and user

```sql
-- Run as root / with a DBA account
CREATE DATABASE plugininsight
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

CREATE USER 'plugininsight'@'127.0.0.1'
    IDENTIFIED BY '<STRONG_DB_PASSWORD>';

GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP
    ON plugininsight.*
    TO 'plugininsight'@'127.0.0.1';

FLUSH PRIVILEGES;
```

> The schema is created automatically by `Migrations::run()` on the first cron execution.
> No manual `CREATE TABLE` statements are needed.

---

## 4. RabbitMQ — broker, exchange, and queues

```bash
# Enable the management HTTP API plugin (needed by the admin panel)
rabbitmq-plugins enable rabbitmq_management

# Create the application vhost and user
rabbitmqctl add_vhost /
rabbitmqctl add_user plugininsight '<STRONG_RABBITMQ_PASSWORD>'
rabbitmqctl set_permissions -p / plugininsight ".*" ".*" ".*"
```

Declare the fanout exchange and queues (run once; idempotent):

```bash
# Using the management HTTP API (replace credentials)
BASE="http://127.0.0.1:15672/api"
AUTH="-u plugininsight:<STRONG_RABBITMQ_PASSWORD>"

# Fanout exchange
curl -s $AUTH -X PUT "$BASE/exchanges/%2F/plugin.analysis.all" \
  -H "Content-Type: application/json" \
  -d '{"type":"fanout","durable":true}'

# Queues (create each one and bind it to the exchange)
for Q in plugin.analysis.ai plugin.analysis.basic plugin.analysis.security; do
  curl -s $AUTH -X PUT "$BASE/queues/%2F/$Q" \
    -H "Content-Type: application/json" \
    -d '{"durable":true}'
  curl -s $AUTH -X POST "$BASE/bindings/%2F/e/plugin.analysis.all/q/$Q" \
    -H "Content-Type: application/json" \
    -d '{"routing_key":""}'
done
```

---

## 5. Shared configuration files

These files live at `/webs/plugininsight/` and are included by all sub-projects.

### `dbcon.php`

```php
<?php

declare(strict_types=1);

const DB_HOST    = '127.0.0.1';
const DB_PORT    = 3306;
const DB_NAME    = 'plugininsight';
const DB_USER    = 'plugininsight';
const DB_PASS    = '<STRONG_DB_PASSWORD>';
const DB_CHARSET = 'utf8mb4';

function db_connect(): mysqli
{
    $db = new mysqli(DB_HOST, DB_USER, DB_PASS, DB_NAME, DB_PORT);

    if ($db->connect_errno) {
        throw new RuntimeException(
            'DB connection failed: ' . $db->connect_error,
            $db->connect_errno
        );
    }

    $db->set_charset(DB_CHARSET);

    return $db;
}
```

### `secrets.php`

```php
<?php

declare(strict_types=1);

/**
 * Application secrets — never commit real values to version control.
 * This file lives outside the web root alongside dbcon.php.
 */

/** HMAC key for password-reset token hashing. Generate with: openssl rand -hex 32 */
const APP_SECRET = '<64_HEX_CHARS>';

/** Address used in the From: header of system e-mails. */
const MAIL_FROM = 'noreply@plugininsight.com';

/** Public base URL (no trailing slash). */
const APP_URL = 'https://www.plugininsight.com';
```

### `rabbitmq.php` (in `crons/`)

Copy the example and fill in credentials:

```bash
cp /webs/plugininsight/crons/rabbitmq.example.php \
   /webs/plugininsight/crons/rabbitmq.php
```

```php
<?php

declare(strict_types=1);

const RABBITMQ_HOST     = '127.0.0.1';
const RABBITMQ_PORT     = 5672;
const RABBITMQ_USER     = 'plugininsight';
const RABBITMQ_PASS     = '<STRONG_RABBITMQ_PASSWORD>';
const RABBITMQ_VHOST    = '/';
const RABBITMQ_EXCHANGE = 'plugin.analysis.all';
```

Set permissions so only the system user can read it:

```bash
chown plugininsight:plugininsight /webs/plugininsight/crons/rabbitmq.php
chmod 640 /webs/plugininsight/crons/rabbitmq.php
chown plugininsight:plugininsight /webs/plugininsight/dbcon.php \
                                   /webs/plugininsight/secrets.php
chmod 640 /webs/plugininsight/dbcon.php \
          /webs/plugininsight/secrets.php
```

---

## 6. PHP-FPM pool

Create `/etc/angie/php/plugininsight-php8.4.conf` (Angie `include` fragment):

```nginx
fastcgi_pass unix:/var/run/php/plugininsight84.sock;
fastcgi_index index.php;
fastcgi_buffering off;
fastcgi_buffer_size 128k;
fastcgi_buffers 256 16k;
fastcgi_busy_buffers_size 256k;
fastcgi_hide_header X-Powered-By;
fastcgi_hide_header X-Pingback;
fastcgi_intercept_errors off;
fastcgi_split_path_info ^(.+\.php)(.*)$;
fastcgi_temp_file_write_size 256k;
try_files $fastcgi_script_name =404;
set $path_info $fastcgi_path_info;
fastcgi_param PHP_ADMIN_VALUE open_basedir=/webs/plugininsight/:/usr/lib/php/:/var/lib/php/:/tmp/:/dev/urandom;
fastcgi_param PATH_INFO $path_info;
include fastcgi_params;
```

Create the PHP-FPM pool `/etc/php/8.4/fpm/pool.d/plugininsight.conf`:

```ini
[plugininsight]
user  = plugininsight
group = plugininsight

listen = /var/run/php/plugininsight84.sock
listen.owner = www-data
listen.group = www-data
listen.mode  = 0660

pm                   = dynamic
pm.max_children      = 20
pm.start_servers     = 4
pm.min_spare_servers = 2
pm.max_spare_servers = 8
pm.max_requests      = 500

php_admin_value[error_log]    = /webs/plugininsight/logs/php-fpm-error.log
php_admin_value[open_basedir] = /webs/plugininsight/:/usr/lib/php/:/var/lib/php/:/tmp/:/dev/urandom
php_admin_flag[log_errors]    = on
```

```bash
systemctl restart php8.4-fpm
```

---

## 7. Angie (nginx fork) — virtual hosts

### 7.1 www.plugininsight.com

Create `/etc/angie/http.d/www.plugininsight.com.conf`:

```nginx
# HTTP → HTTPS redirects
server {
  listen 80; listen [::]:80;
  server_name www.plugininsight.com;
  access_log off;
  error_log /webs/plugininsight/logs/angie-www.plugininsight.com-error.log warn;
  return 301 https://www.plugininsight.com$request_uri;
}
server {
  listen 80; listen [::]:80;
  server_name plugininsight.com;
  access_log off;
  return 301 https://plugininsight.com$request_uri;
}

# Non-www → www HTTPS redirect
server {
  listen 443 ssl; listen [::]:443 ssl;
  http2 on;
  server_name plugininsight.com;
  ssl_certificate     /etc/letsencrypt/live/www.plugininsight.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/www.plugininsight.com/privkey.pem;
  return 301 https://www.plugininsight.com$request_uri;
}

# Main site
server {
  listen 443 ssl; listen [::]:443 ssl;
  http2 on;

  ssl_certificate         /etc/letsencrypt/live/www.plugininsight.com/fullchain.pem;
  ssl_certificate_key     /etc/letsencrypt/live/www.plugininsight.com/privkey.pem;
  ssl_trusted_certificate /etc/letsencrypt/live/www.plugininsight.com/chain.pem;
  ssl_protocols       TLSv1.2 TLSv1.3;
  ssl_prefer_server_ciphers on;
  ssl_ciphers         HIGH:!aNULL:!MD5;
  ssl_session_cache   shared:plugininsight:32m;
  ssl_session_timeout 1d;
  ssl_session_tickets off;

  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
  add_header X-Frame-Options "SAMEORIGIN";
  add_header X-Content-Type-Options "nosniff" always;
  add_header Referrer-Policy "origin-when-cross-origin" always;

  server_name www.plugininsight.com;
  root  /webs/plugininsight/www.plugininsight.com;
  index index.php index.html;

  access_log /webs/plugininsight/logs/angie-www.plugininsight.com-access.log combined buffer=512k flush=1m;
  error_log  /webs/plugininsight/logs/angie-www.plugininsight.com-error.log warn;

  # Block dotfiles except .well-known
  location ~ /\.(?!well-known) { deny all; }
  location ~* ^/\.well-known/acme-challenge/ { allow all; try_files $uri $uri/ =404; }

  # Block bad user agents
  if ($http_user_agent = "") { return 400; }

  # Block sensitive file extensions
  location ~* \.(?:conf|sql|sh|log)$ { return 400; }

  # Static asset caching
  location ~ \.(?:css|js)(\.map)?$ { etag on; expires 1d; add_header Cache-Control "public, no-transform"; }
  location ~ \.(?:ico|png|jpg|jpeg|gif|webp|svg|woff2?)$ { etag on; expires max; add_header Cache-Control "public, no-transform"; }

  # Front-controller rewrite
  try_files $uri $uri/ /index.php?$args;

  location ~ [^/]\.php(/|$) {
    include /etc/angie/php/plugininsight-php8.4.conf;
  }
}
```

### 7.2 api.plugininsight.com

Create `/etc/angie/http.d/api.plugininsight.com.conf`:

```nginx
server {
  listen 80; listen [::]:80;
  server_name api.plugininsight.com;
  access_log off;
  error_log /webs/plugininsight/logs/angie-api.plugininsight.com-error.log warn;
  return 301 https://api.plugininsight.com$request_uri;
}

server {
  listen 443 ssl; listen [::]:443 ssl;
  http2 on;

  ssl_certificate         /etc/letsencrypt/live/api.plugininsight.com/fullchain.pem;
  ssl_certificate_key     /etc/letsencrypt/live/api.plugininsight.com/privkey.pem;
  ssl_trusted_certificate /etc/letsencrypt/live/api.plugininsight.com/chain.pem;
  ssl_protocols       TLSv1.2 TLSv1.3;
  ssl_prefer_server_ciphers on;
  ssl_ciphers         HIGH:!aNULL:!MD5;
  ssl_session_cache   shared:plugininsight:32m;
  ssl_session_timeout 1d;
  ssl_session_tickets off;

  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains; preload" always;
  add_header X-Frame-Options "SAMEORIGIN";
  add_header X-Content-Type-Options "nosniff" always;
  add_header Referrer-Policy "origin-when-cross-origin" always;

  server_name api.plugininsight.com;
  root  /webs/plugininsight/api.plugininsight.com;
  index index.php;

  access_log /webs/plugininsight/logs/angie-api.plugininsight.com-access.log combined buffer=512k flush=1m;
  error_log  /webs/plugininsight/logs/angie-api.plugininsight.com-error.log warn;

  # Limit upload body size to 130 MB (plugin ZIPs up to 128 MB + overhead)
  client_max_body_size 130m;

  location ~ /\.(?!well-known) { deny all; }
  location ~* ^/\.well-known/acme-challenge/ { allow all; try_files $uri $uri/ =404; }
  if ($http_user_agent = "") { return 400; }

  try_files $uri $uri/ /index.php?$args;

  location ~ [^/]\.php(/|$) {
    include /etc/angie/php/plugininsight-php8.4.conf;
  }
}
```

Reload Angie after creating/editing vhost files:

```bash
angie -t && systemctl reload angie
# or, if using nginx:
# nginx -t && systemctl reload nginx
```

---

## 8. TLS certificates (Let's Encrypt)

Issue certificates before enabling the HTTPS vhosts (use the HTTP-01 challenge):

```bash
certbot certonly --webroot \
  -w /webs/plugininsight/www.plugininsight.com \
  -d www.plugininsight.com \
  -d plugininsight.com \
  --email <ADMIN_EMAIL> --agree-tos --non-interactive

certbot certonly --webroot \
  -w /webs/plugininsight/api.plugininsight.com \
  -d api.plugininsight.com \
  --email <ADMIN_EMAIL> --agree-tos --non-interactive
```

Auto-renewal is handled by the certbot systemd timer (installed automatically by certbot).
Add a deploy hook to reload Angie after renewal:

```bash
cat > /etc/letsencrypt/renewal-hooks/deploy/reload-angie.sh << 'EOF'
#!/bin/bash
systemctl reload angie 2>/dev/null || systemctl reload nginx
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-angie.sh
```

---

## 9. Frontend — www.plugininsight.com

### 9.1 Deploy the code

```bash
# Clone or copy the repository
git clone <REPO_URL> /tmp/plugininsight-src

# Copy the frontend subtree
rsync -av --delete /tmp/plugininsight-src/www.plugininsight.com/ \
      /webs/plugininsight/www.plugininsight.com/

chown -R plugininsight:plugininsight /webs/plugininsight/www.plugininsight.com
```

### 9.2 Create the first admin user

There is no web-based registration flow that grants admin rights. Create the first
admin user directly in the database:

```bash
# 1. Register via the web UI at https://www.plugininsight.com/register/
#    Use your real admin e-mail address.
#
# 2. Elevate to admin in the database:
mysql -u plugininsight -p plugininsight <<'SQL'
UPDATE `user`
   SET user_is_admin = 1
 WHERE email = '<YOUR_ADMIN_EMAIL>';
SQL
```

After this, the `/admin/` panel is accessible and you can manage other users from there.

### 9.3 Verify

```bash
# PHP syntax check on all src/ files
for f in /webs/plugininsight/www.plugininsight.com/src/*.php; do
  php8.4 -l "$f" || echo "SYNTAX ERROR: $f"
done

# PSR-12 check
/webs/plugininsight/vendor/bin/phpcs --standard=PSR12 \
  /webs/plugininsight/www.plugininsight.com/src/ \
  /webs/plugininsight/www.plugininsight.com/index.php

# PHPStan level 6
cd /webs/plugininsight/www.plugininsight.com
/webs/plugininsight/vendor/bin/phpstan analyse --level=6 src/ index.php
```

---

## 10. Upload API — api.plugininsight.com

```bash
rsync -av --delete /tmp/plugininsight-src/api.plugininsight.com/ \
      /webs/plugininsight/api.plugininsight.com/

chown -R plugininsight:plugininsight /webs/plugininsight/api.plugininsight.com
```

The API uses the same `dbcon.php`, `secrets.php`, and `rabbitmq.php` as the crons.
No additional configuration is needed beyond those files.

Enable the API in the admin panel under **Settings → API Settings → Active**.

---

## 11. Cron scripts and systemd timers

### 11.1 Deploy

```bash
rsync -av --delete /tmp/plugininsight-src/crons/ \
      /webs/plugininsight/crons/

chown -R plugininsight:plugininsight /webs/plugininsight/crons
```

### 11.2 Composer dependencies

The AMQP publisher (`RabbitMqPublisher`) uses the `php-amqplib` package. Install it:

```bash
cd /webs/plugininsight/crons
composer install --no-dev
```

### 11.3 Systemd service files

Create one `.service` + one `.timer` pair per script under `/etc/systemd/system/`.

#### `plugininsight-fetch-new-plugins.service`

```ini
[Unit]
Description=PluginInsight — fetch new plugins from WordPress.org API
After=network-online.target mariadb.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/fetch-new-plugins.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-fetch-new-plugins.timer`

```ini
[Unit]
Description=PluginInsight — fetch new plugins every 5 minutes

[Timer]
OnCalendar=*:0/5
Persistent=true

[Install]
WantedBy=timers.target
```

#### `plugininsight-fetch-all-plugins.service`

```ini
[Unit]
Description=PluginInsight — full sync of all plugins from WordPress.org API
After=network-online.target mariadb.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/fetch-all-plugins.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-fetch-all-plugins.timer`

```ini
[Unit]
Description=PluginInsight — full plugin sync once per day

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

#### `plugininsight-validate-plugins.service`

```ini
[Unit]
Description=PluginInsight — validate plugin ZIPs and publish to RabbitMQ
After=network-online.target mariadb.service rabbitmq-server.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/validate-plugins.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-validate-plugins.timer`

```ini
[Unit]
Description=PluginInsight — validate plugin ZIPs every minute

[Timer]
OnCalendar=*:0/1
Persistent=true

[Install]
WantedBy=timers.target
```

#### `plugininsight-cleanup-plugins.service`

```ini
[Unit]
Description=PluginInsight — remove extracted plugin directories older than 6 hours
After=mariadb.service

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/cleanup-plugins.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-cleanup-plugins.timer`

```ini
[Unit]
Description=PluginInsight — cleanup extracted plugin directories every hour

[Timer]
OnCalendar=*:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

#### `plugininsight-fetch-wp-versions.service`

```ini
[Unit]
Description=PluginInsight — fetch WordPress core version list
After=network-online.target mariadb.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/fetch-wp-versions.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-fetch-wp-versions.timer`

```ini
[Unit]
Description=PluginInsight — fetch WordPress core versions every hour

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

#### `plugininsight-fetch-wp-locales.service`

```ini
[Unit]
Description=PluginInsight — fetch WordPress locale list
After=network-online.target mariadb.service
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/bin/php8.4 /webs/plugininsight/crons/fetch-wp-locales.php
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/crons
StandardOutput=journal
StandardError=journal
```

#### `plugininsight-fetch-wp-locales.timer`

```ini
[Unit]
Description=PluginInsight — fetch WordPress locales once per week

[Timer]
OnCalendar=weekly
Persistent=true

[Install]
WantedBy=timers.target
```

### 11.4 Enable and start all timers

```bash
systemctl daemon-reload

# Enable (autostart on boot) and start all six timers at once
systemctl enable --now \
  plugininsight-fetch-new-plugins.timer \
  plugininsight-fetch-all-plugins.timer \
  plugininsight-validate-plugins.timer \
  plugininsight-cleanup-plugins.timer \
  plugininsight-fetch-wp-versions.timer \
  plugininsight-fetch-wp-locales.timer
```

### 11.5 Run scripts manually (for testing)

```bash
sudo -u plugininsight php8.4 /webs/plugininsight/crons/fetch-new-plugins.php
sudo -u plugininsight php8.4 /webs/plugininsight/crons/validate-plugins.php
sudo -u plugininsight php8.4 /webs/plugininsight/crons/cleanup-plugins.php
```

---

## 12. Analysis runners

Each analysis runner (e.g. `runner-php-compatibility`) lives in
`/webs/plugininsight/runners/<name>/` and is a standalone process that:

1. Connects to RabbitMQ and consumes from its dedicated queue
   (e.g. `plugin.analysis.basic`).
2. Runs its analysis on the extracted plugin directory.
3. Inserts one row into `pluginresult` with a JSON result conforming to the schema:

```json
{
  "score":        { "grade": "A", "percentage": 95, "reasoning": "…" },
  "metrics":      { },
  "issues":       [ ],
  "presentation": { }
}
```

Runners are registered in the `runner` table via the admin panel
(**Admin → Analysis Runners → Add runner**). Each runner record stores:
- `runner_name` — human-readable label
- `runner_slug` — URL-safe identifier (e.g. `php-compatibility`)
- `runner_queue` — RabbitMQ queue name (e.g. `plugin.analysis.basic`)
- `runner_active` — whether the runner is currently enabled

Deploy each runner's directory, install its dependencies, and configure it to
consume from its assigned queue with the same `plugininsight` RabbitMQ credentials.

---

## 13. First-run verification

```bash
# Check all timers are active
systemctl list-timers 'plugininsight-*'

# Watch cron output in real time
journalctl -u plugininsight-fetch-new-plugins.service -f
journalctl -u plugininsight-validate-plugins.service -f

# Confirm database rows are being inserted
mysql -u plugininsight -p plugininsight \
  -e "SELECT COUNT(*) FROM plugin; SELECT COUNT(*) FROM plugin_version;"

# Check RabbitMQ queue depths
curl -s -u plugininsight:<RABBITMQ_PASS> \
  http://127.0.0.1:15672/api/queues/%2F/ \
  | python3 -m json.tool | grep -E '"name"|"messages"'

# Check the web frontend is serving
curl -sI https://www.plugininsight.com/ | head -5

# Check the upload API
curl -sI https://api.plugininsight.com/ | head -5
```

---

## 14. Maintenance reference

### Logs

| What | Path |
|---|---|
| PHP-FPM errors | `/webs/plugininsight/logs/php-fpm-error.log` |
| www access log | `/webs/plugininsight/logs/angie-www.plugininsight.com-access.log` |
| www error log | `/webs/plugininsight/logs/angie-www.plugininsight.com-error.log` |
| API access log | `/webs/plugininsight/logs/angie-api.plugininsight.com-access.log` |
| Cron output | `journalctl -u plugininsight-<script-name>.service` |

### Useful commands

```bash
# View recent cron runs
journalctl -u 'plugininsight-*' --since "1 hour ago"

# Trigger a validate run immediately (without waiting for the timer)
systemctl start plugininsight-validate-plugins.service

# Check schema version in DB
mysql -u plugininsight -p plugininsight \
  -e "SELECT setting_key, setting_value FROM plugin_schema_meta;"

# Disk usage of extracted plugin files
du -sh /webs/plugininsight/extracted/ /webs/plugininsight/zipfiles/
```

### Code quality checks (run before any deployment)

```bash
# PHP syntax — all modified files
php8.4 -l <file.php>

# PSR-12 — frontend + crons
/webs/plugininsight/vendor/bin/phpcs --standard=PSR12 \
  /webs/plugininsight/www.plugininsight.com/src/ \
  /webs/plugininsight/www.plugininsight.com/index.php \
  /webs/plugininsight/crons/src/ \
  /webs/plugininsight/crons/*.php

# PHPStan level 6 — frontend
cd /webs/plugininsight/www.plugininsight.com
/webs/plugininsight/vendor/bin/phpstan analyse --level=6 src/ index.php
```