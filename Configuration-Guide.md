This document describes all the infrastructure, credentials, and services required to run PluginInsight from scratch.

---

## 1. Directory layout

```
/webs/plugininsight/
├── www.plugininsight.com/   # Frontend (PHP + Bootstrap 5)
├── api.plugininsight.com/   # Upload API
├── crons/                   # Data ingestion CLI scripts
├── runners/                 # RabbitMQ consumer workers
│   ├── reporter/            # Inserts results into DB
│   ├── runner-coding-standards/
│   ├── runner-hooks/
│   ├── runner-php-compatibility/
│   ├── runner-translate/
│   └── runner-wp-since/
├── extracted/               # Extracted plugin ZIPs (runtime, gitignored)
├── zipfiles/                # Raw ZIPs from API uploads (runtime, gitignored)
├── logs/                    # Application logs (runtime, gitignored)
├── dbcon.php                # DB connection — copy from dbcon.php.example
└── secrets.php              # App secrets — copy from secrets.php.example
```

---

## 2. System requirements

| Component | Version |
|---|---|
| PHP | 8.3 – 8.5 (CLI + FPM) |
| MariaDB | 11.4+ |
| RabbitMQ | 3.12+ (with Management Plugin) |
| Angie (nginx fork) | Any recent release |
| PHP extensions | `mysqli`, `zip`, `mbstring`, `intl`, `curl` |
| Composer | 2.x (for runners with PHP dependencies) |

---

## 3. System user

All web processes and cron jobs run as a dedicated user:

```bash
useradd --system --shell /usr/sbin/nologin --home /webs/plugininsight plugininsight
chown -R plugininsight:plugininsight /webs/plugininsight
```

---

## 4. Database

### 4.1 Create DB and user

```sql
CREATE DATABASE plugininsight CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'plugininsight'@'127.0.0.1' IDENTIFIED BY 'your_password_here';
GRANT ALL PRIVILEGES ON plugininsight.* TO 'plugininsight'@'127.0.0.1';
FLUSH PRIVILEGES;
```

### 4.2 Schema

Schema is managed automatically via migrations. On first run of any cron script the full schema is created. No manual SQL import is needed.

### 4.3 dbcon.php

```bash
cp /webs/plugininsight/dbcon.php.example /webs/plugininsight/dbcon.php
# Edit dbcon.php and set DB_PASS to the password chosen above
```

---

## 5. Application secrets

```bash
cp /webs/plugininsight/secrets.php.example /webs/plugininsight/secrets.php
```

Edit `secrets.php`:

- **`APP_SECRET`** — 64-character hex HMAC key. Generate with:
  ```bash
  php -r "echo bin2hex(random_bytes(32));"
  ```
- **`MAIL_FROM`** — From address for password-reset emails.
- **`APP_URL`** — Public base URL of the frontend, no trailing slash.

---

## 6. RabbitMQ

### 6.1 Install and enable Management Plugin

```bash
rabbitmq-plugins enable rabbitmq_management
systemctl restart rabbitmq-server
```

Management UI is available at `http://127.0.0.1:15672` (default credentials: `guest` / `guest`).

### 6.2 Exchange topology

Create the following exchanges and bindings via the Management UI or `rabbitmqadmin`:

**Exchanges (all fanout):**

| Exchange | Type | Purpose |
|---|---|---|
| `plugin.analysis.all` | fanout | Entry point — receives validated plugin messages |
| `plugin.analysis.ai` | fanout | Fan-out to AI analysis runners |
| `plugin.analysis.basic` | fanout | Fan-out to basic analysis runners |
| `plugin.analysis.security` | fanout | Fan-out to security runners |
| `plugin.analysis.reports` | fanout | Receives runner result reports |

**Exchange-to-exchange bindings:**
- `plugin.analysis.all` → `plugin.analysis.ai`
- `plugin.analysis.all` → `plugin.analysis.basic`
- `plugin.analysis.all` → `plugin.analysis.security`

**Queues and bindings (basic exchange):**

| Queue | Bound to |
|---|---|
| `plugin.analysis.runner-coding-standards` | `plugin.analysis.basic` |
| `plugin.analysis.runner-hooks` | `plugin.analysis.basic` |
| `plugin.analysis.runner-php-compatibility` | `plugin.analysis.basic` |
| `plugin.analysis.runner-translate` | `plugin.analysis.basic` |
| `plugin.analysis.runner-wp-since` | `plugin.analysis.basic` |

**Queue for reporter:**

| Queue | Bound to |
|---|---|
| `plugin.analysis.reports` | `plugin.analysis.reports` |

> **Note:** `plugin.analysis.ai` and `plugin.analysis.security` currently have no queue bindings — messages are discarded silently until runner queues are created for those exchanges.

---

## 7. PHP-FPM pool

Create `/etc/php/8.4/fpm/pool.d/plugininsight.conf`:

```ini
[plugininsight]
user  = plugininsight
group = plugininsight

listen = /var/run/php/plugininsight84.sock
listen.owner = www-data
listen.group = www-data
listen.mode  = 0660

pm = dynamic
pm.max_children      = 20
pm.start_servers     = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 5

php_admin_value[open_basedir] = /webs/plugininsight/:/usr/lib/php/:/var/lib/php/:/tmp/:/dev/urandom
php_admin_value[upload_max_filesize] = 32M
php_admin_value[post_max_size]       = 32M
php_admin_value[max_execution_time]  = 60
```

```bash
systemctl reload php8.4-fpm
```

---

## 8. Angie (nginx) virtual hosts

Place the following config files in `/etc/angie/http.d/`:

- `www.plugininsight.com.conf` — frontend vhost
- `api.plugininsight.com.conf` — upload API vhost

Both vhosts:
- Redirect HTTP → HTTPS
- Use TLS certificates from Let's Encrypt (`/etc/letsencrypt/live/<domain>/`)
- Pass PHP requests via FastCGI to the PHP-FPM socket: `/var/run/php/plugininsight84.sock`
- Include `/etc/angie/php/plugininsight-php8.4.conf` for FastCGI parameters
- Set `open_basedir` to `/webs/plugininsight/`

### 8.1 PHP FastCGI snippet

`/etc/angie/php/plugininsight-php8.4.conf`:

```nginx
fastcgi_pass unix:/var/run/php/plugininsight84.sock;
fastcgi_index index.php;
fastcgi_buffering off;
fastcgi_hide_header X-Powered-By;
fastcgi_intercept_errors off;
fastcgi_split_path_info ^(.+\.php)(.*)$;
try_files $fastcgi_script_name =404;
set $path_info $fastcgi_path_info;
fastcgi_param PHP_ADMIN_VALUE open_basedir=/webs/plugininsight/:/usr/lib/php/:/var/lib/php/:/tmp/:/dev/urandom;
fastcgi_param PATH_INFO $path_info;
include fastcgi_params;
```

### 8.2 TLS certificates

```bash
certbot certonly --webroot -w /webs/plugininsight/www.plugininsight.com \
    -d www.plugininsight.com -d plugininsight.com

certbot certonly --webroot -w /webs/plugininsight/api.plugininsight.com \
    -d api.plugininsight.com
```

---

## 9. Cron jobs (systemd timers)

Each cron is a **oneshot systemd service** paired with a **timer**.

Place service and timer files in `/etc/systemd/system/`.

| Timer | Schedule | Script |
|---|---|---|
| `plugininsight-fetch-new-plugins.timer` | Every 5 min | `crons/fetch-new-plugins.php` |
| `plugininsight-fetch-all-plugins.timer` | Daily 02:00 UTC | `crons/fetch-all-plugins.php` |
| `plugininsight-validate-plugins.timer` | Every 1 min | `crons/validate-plugins.php` |
| `plugininsight-cleanup-plugins.timer` | Every 1 hour | `crons/cleanup-plugins.php` |
| `plugininsight-fetch-wp-locales.timer` | Weekly | `crons/fetch-wp-locales.php` |
| `plugininsight-fetch-wp-versions.timer` | Weekly | `crons/fetch-wp-versions.php` |

### Enable and start all timers

```bash
systemctl daemon-reload
systemctl enable --now \
    plugininsight-fetch-new-plugins.timer \
    plugininsight-fetch-all-plugins.timer \
    plugininsight-validate-plugins.timer \
    plugininsight-cleanup-plugins.timer \
    plugininsight-fetch-wp-locales.timer \
    plugininsight-fetch-wp-versions.timer
```

### Check timer status

```bash
systemctl list-timers 'plugininsight-*'
journalctl -u plugininsight-validate-plugins.service -f
```

---

## 10. Runners (RabbitMQ consumers)

Runners are long-running PHP processes managed by the systemd template unit `plugin-insights@.service`:

```ini
# /etc/systemd/system/plugin-insights@.service
[Unit]
Description=Plugin Insight Runner %i
After=network.target rabbitmq-server.service

[Service]
User=plugininsight
Group=plugininsight
WorkingDirectory=/webs/plugininsight/runners/%i
ExecStart=/usr/bin/php /webs/plugininsight/runners/%i/bin/runner
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 10.1 Runner environment files

Each runner reads its config from a `.env` file in its directory. Copy the example and fill in values:

```bash
# For each runner:
cd /webs/plugininsight/runners/runner-hooks
cp .env.example .env
# Edit .env with real RabbitMQ credentials and queue names

# For the reporter:
cd /webs/plugininsight/runners/reporter
cp .env.example .env
# Edit .env with real RabbitMQ + MariaDB credentials
```

**Runner `.env` variables:**

| Variable | Description |
|---|---|
| `RABBITMQ_HOST` | RabbitMQ host (default: `127.0.0.1`) |
| `RABBITMQ_PORT` | RabbitMQ AMQP port (default: `5672`) |
| `RABBITMQ_USER` | RabbitMQ username |
| `RABBITMQ_PASSWORD` | RabbitMQ password |
| `RABBITMQ_VHOST` | RabbitMQ vhost (default: `/`) |
| `RABBITMQ_INPUT_QUEUE` | Queue this runner consumes from |
| `RABBITMQ_REPORT_EXCHANGE` | Exchange to publish results to (reports exchange) |
| `RUNNER_CATEGORY` | Runner category (`basic`, `ai`, `security`) |
| `RUNNER_NAME` | Runner name slug |

**Reporter `.env` variables** (in addition to RabbitMQ vars above):

| Variable | Description |
|---|---|
| `MARIADB_HOST` | MariaDB host |
| `MARIADB_PORT` | MariaDB port |
| `MARIADB_USER` | MariaDB username |
| `MARIADB_PASSWORD` | MariaDB password |
| `MARIADB_DATABASE` | Database name (`plugininsight`) |

### 10.2 Install PHP dependencies

```bash
for runner in /webs/plugininsight/runners/*/; do
    if [ -f "$runner/composer.json" ]; then
        cd "$runner" && composer install --no-dev
    fi
done
```

### 10.3 Enable runners

```bash
systemctl daemon-reload

# Enable each active runner (slugs must match directories under runners/):
systemctl enable --now plugin-insights@runner-coding-standards.service
systemctl enable --now plugin-insights@runner-hooks.service
systemctl enable --now plugin-insights@runner-php-compatibility.service
systemctl enable --now plugin-insights@runner-translate.service
systemctl enable --now plugin-insights@runner-wp-since.service
systemctl enable --now plugin-insights@reporter.service
```

---

## 11. Sudoers rule (runner restart from admin panel)

The admin panel can restart runners via `sudo systemctl restart`. Grant the `plugininsight` user this permission:

```bash
cat > /etc/sudoers.d/plugininsight-runners << 'EOF'
plugininsight ALL=(root) NOPASSWD: /usr/bin/systemctl restart plugin-insights@runner-*.service
plugininsight ALL=(root) NOPASSWD: /usr/bin/systemctl start plugin-insights@runner-*.service
plugininsight ALL=(root) NOPASSWD: /usr/bin/systemctl stop plugin-insights@runner-*.service
EOF
chmod 0440 /etc/sudoers.d/plugininsight-runners
visudo -c   # Verify syntax
```

---

## 12. Runtime directories

Ensure these directories exist and are writable by `plugininsight`:

```bash
mkdir -p /webs/plugininsight/extracted
mkdir -p /webs/plugininsight/zipfiles
mkdir -p /webs/plugininsight/logs
chown -R plugininsight:plugininsight \
    /webs/plugininsight/extracted \
    /webs/plugininsight/zipfiles \
    /webs/plugininsight/logs
```

---

## 13. First-run checklist

1. [ ] Create system user `plugininsight`
2. [ ] Create MariaDB database and user
3. [ ] Copy and configure `dbcon.php` from `dbcon.php.example`
4. [ ] Copy and configure `secrets.php` from `secrets.php.example`
5. [ ] Set up RabbitMQ exchanges, queues, and bindings (Section 6)
6. [ ] Configure PHP-FPM pool (Section 7)
7. [ ] Configure Angie vhosts and obtain TLS certificates (Section 8)
8. [ ] Install systemd service + timer files; enable timers (Section 9)
9. [ ] Copy and configure each runner's `.env` (Section 10.1)
10. [ ] Run `composer install` in each runner directory (Section 10.2)
11. [ ] Install sudoers rule (Section 11)
12. [ ] Create runtime directories (Section 12)
13. [ ] Run `php8.4 crons/fetch-all-plugins.php` manually for initial data load
14. [ ] Verify timers: `systemctl list-timers 'plugininsight-*'`
15. [ ] Enable and start all runners (Section 10.3)