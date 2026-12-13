# Server deployment — live inventory

The **actual running state** of production, captured **2026-12-13** (read-only probes).
This is the concrete companion to [deployment-and-queues.md](./deployment-and-queues.md)
(conceptual topology, queues, deploy procedure) and `CLAUDE.local.md` (the day-to-day
commands). When they disagree, re-verify on the box — this file is a snapshot.

> **One box since 2026-12-13.** Boxes A (`10.0.0.2`), B (`10.0.0.3`) and the Firecrawl
> box (`10.0.0.4`) were deleted. Anything describing a "web box / worker box" split, an
> rsync deploy to `10.0.0.3`, or a staging box is history — see the Knowledge changelog
> in [main.md](./main.md).

## Box D — `serfix-d` (the whole estate)

| | |
|---|---|
| Provider | Hetzner **dedicated** (not Cloud) |
| Public IP | `49.12.86.167` |
| Private IP | `10.0.1.2` (VLAN `enp0s31f6.4000`, `10.0.0.0/16` reachable) |
| OS / kernel | Ubuntu **26.04 LTS** / 6.8–7.0 |
| Resources | **8 vCPU · 62 GiB RAM · 2.0 TB** (`/dev/md2`, software RAID, ~11% used) |
| Swap | `/dev/md0` 128 GiB partition **+** `/swapfile` 8 GiB (memory `no-swap-memory-livelock`) |
| Docker | 29.1.3 · Compose 2.40.3 |
| Firewall (ufw) | 22, 80, 443, 25 open; **all ports open to `10.0.0.0/16`** (fleet nodes reach Redis/MariaDB this way) |

### Web serving

**Apache2 on the host**, `:80`/`:443`, TLS via Let's Encrypt (`certbot` systemd timer).
Enabled vhosts: `serfix.io`, `ebq.io`, `host.ebq.io`, `marketing.ebq.io`, `mkc.ebq.io`
(each with an `-le-ssl` sibling). The app vhost:

- `DocumentRoot /var/www/ebq/public`, `AllowEncodedSlashes NoDecode`, `AllowOverride All`
- `<LocationMatch "^/_dusk"> Require all denied` (memory `prod-app-env-local-risk`)
- `ProxyTimeout 400` — the AI-writer path chains Serper/LLM calls up to ~5 min
  ([ai/writer.md](./ai/writer.md)); global `Timeout 300` in `apache2.conf`
- HSTS + `nosniff` + `SAMEORIGIN` + `strict-origin-when-cross-origin` headers

**There is no mod_php.** `/etc/apache2/conf-enabled/php-ebq-fpm.conf` routes every
`.php` to `SetHandler "proxy:fcgi://127.0.0.1:9000"` — i.e. into the **`ebq-fpm-1`
container**, which runs `network_mode: host` and listens on `127.0.0.1:9000`.

> ⚠️ The host's own php is **8.5** (Ubuntu 26.04 ships no 8.3) and the app requires 8.3.
> The only 8.3 lives in the `ebq-app:8.3` image. Never invoke the host binary — use the
> `art` / `artdev` / `pdev` / `composer-dev` wrappers (`CLAUDE.local.md`).

FPM pool inside the container: `pm=dynamic`, **`pm.max_children=60`**, start 8 /
min-spare 4 / max-spare 16, **`pm.max_requests=1000`**; `memory_limit=512M`,
`max_execution_time=0` (so Apache's `ProxyTimeout 400` is the real ceiling — the old
`request_terminate_timeout=400` is not set in the container pool). History of why the
pool is sized this way: memories `fpm-pool-504-starvation`, `ai-writer-504-timeout-layers`.

**Opcache — this reversed with the move to box D.** The container runs
`opcache.enable=On`, **`validate_timestamps=On`**, **`revalidate_freq=2`**, so a `.php`
edit under `/var/www/ebq` is served within ~2s with **no restart**. Box A needed a full
`systemctl restart php8.3-fpm`; that step is obsolete. The new hazard is the mirror
image: an uncommitted edit in the live tree *self-deploys*, which is why work happens in
`/var/www/ebq-dev` (`CLAUDE.local.md`).

### App containers — `docker-compose.appstack.yml`

| Container | Role |
|---|---|
| `ebq-fpm-1` | PHP-FPM, the web app |
| `ebq-horizon-1` | Laravel Horizon master — **every** queue |
| `ebq-scheduler-1` | `schedule:work` (drives `routes/console.php`) |
| `ebq-fleet-1` | fleet/autoscaling jobs (admin fleet UI depends on it — memory `admin-fleet-async-ui`) |

All `network_mode: host`, all bind-mounting `/var/www/ebq`. There is no supervisor
config any more — the box-A `ebq-queue-*` supervisor programs are gone.

### Data services (host, not containers)

- **MariaDB 11.8.6** (⚠️ MariaDB, not MySQL — Laravel `mysql` driver). Live schema is
  **`ebq_v2`** (~6.8 GB); a legacy `ebq` schema (~0.1 GB) and `marketing` also exist, plus
  Postal's `postal-server-1` (~2.0 GB). Binds `127.0.0.1` + `10.0.1.2`.
  - `innodb_buffer_pool_size = 24G`, `innodb_flush_log_at_trx_commit = 1`,
    `max_connections = 300` (memory `mariadb-tuning-2026-07` describes the box-A values —
    2G buffer pool — which no longer apply).
  - **`log_bin` is enabled** (`/var/log/mysql/ebq-bin`). Binary logging was *off* on box A;
    it is on here, which is what would make point-in-time recovery possible between nightly
    dumps — see [reference/backups.md](./reference/backups.md).
  - **One nightly local-only dump** at 03:30 (`ebq-db-backup` systemd timer,
    `scripts/db/backup.sh`; restore path proven 2026-12-13). Still no offsite copy. The
    `CLAUDE.md` header is the operative warning.
- **Redis** — `bind 127.0.0.1 10.0.1.2`, `requirepass` set. **`appendonly no`** (RDB
  snapshots only — the box-A doc claiming AOF was wrong), no `maxmemory` set, so the
  default **`noeviction`** applies. That default is load-bearing: cache *and* every queue
  share this Redis, and eviction would silently drop jobs.

### Queues — Horizon pools (`config/horizon.php`)

| Pool | procs | queues | timeout | Notes |
|---|---|---|---|---|
| `supervisor-1` | — | `interactive`, `default` | 300s | user-facing + mail |
| `worker-crawl` (`$crawlPool`) | `CRAWLER_MAX_PROCESSES` | `crawl`, `link-crawl` | 300s | page-fetch pipeline; `memory` 2048 |
| `worker-heavy` (`$heavyPool`) | 4 | `sync`, `crawl-finalize` | **3600s** | the long `AnalyzeSiteJob` + GA/GSC sync. Uses the **`redis-long`** connection (`retry_after` 3900 > 3600) so a big finalize is never re-reserved mid-run; `maxTime` 4200, `memory` 1536 |
| content pool | — | `content` | 900s | Content Autopilot writer + images |

`REDIS_QUEUE_RETRY_AFTER=1320` must stay above the longest default-connection timeout.

> **⚠️ Worker memory ceiling (2026-06-18, still current):** Horizon spawns workers from
> `php artisan horizon`, inheriting PHP's CLI default `memory_limit` — Horizon's per-pool
> `memory` key is only a *restart threshold*, not the PHP limit. So the heavy jobs
> `ini_set` their own ceiling at the top of `handle()`: `CrawlPageBatchJob`
> (`crawler.batch_memory_limit`, 512M) and `AnalyzeSiteJob` (`crawler.analyze_memory_limit`,
> 1024M). Ceilings travel with the code to ephemeral nodes too.

**Ephemeral fleet nodes** ([crawler/autoscaling.md](./crawler/autoscaling.md)) run only the
`crawl` service via `docker-compose.ephemeral.yml` — never finalize/sync, so a scale-down
drain can't interrupt a finalize. They rsync code + the worker `.env` from
`HCLOUD_WEB_BOX_IP` (**`10.0.1.2`**) at boot and reach Redis/MariaDB through the
`10.0.0.0/16` ufw allowance.

### Co-located, NON-EBQ services (resource contention; don't touch when deploying EBQ)

- **Postal** mail server (Ruby) — SMTP `:25`, web `:5000`, `:9090`/`:9091`. EBQ sends
  through it (`MAIL_MAILER=postal`, `MAIL_HOST=127.0.0.1`). Memory `email-delivery-postal`.
- **Marketing/booking app** — Node on `:3001`, served from `/var/www/marketing`.
- **`ebq-lighthouse.service`** — Node, `/opt/ebq-intelegence/server.mjs`; this box *is* the
  `LIGHTHOUSE_API_URL` backend.
- Jitsi/Prosody (`meet.ebq.io`) was **purged** 2026-12 — if you find XMPP ports open,
  something came back.

## Deploy mechanism

- **Manual, git-pull based.** `origin = git@github.com:malihaider19967-web/ebq.git`. No CD
  pipeline — `.github/workflows/` is CI only.
- Work in `/var/www/ebq-dev`, deploy by push → `git pull` in `/var/www/ebq`. Full procedure:
  `CLAUDE.local.md` and
  [deployment-and-queues.md](./deployment-and-queues.md#deploying-a-code-change).

## External integrations (from `.env` — keys only, no secrets)

| Purpose | Keys |
|---|---|
| Google OAuth (GSC/GA) | `GOOGLE_CLIENT_ID/SECRET/REDIRECT_URI` |
| Google CAP (JWT validation) | `GOOGLE_CAP_AUDIENCE/JWKS_URL/ISSUERS` |
| LLM | `MISTRAL_API_KEY`, `DEEPSEEK_*`, `OPENAI_*` (per-feature — see [ai/](./ai/)) |
| Images | `IDEOGRAM_API_KEY` (memory `content-image-silent-failure`) |
| SERP | `SERPER_API_KEY` (+ `SERPER_COST_PER_CALL_USD`) |
| Keyword data | `KEYWORDS_EVERYWHERE_API_KEY`, `…_BACKLINKS_ENDPOINT`, `…_COST_PER_KEYWORD_USD` |
| Lighthouse | `LIGHTHOUSE_API_URL/KEY/TIMEOUT_S` (the local `ebq-lighthouse.service`) |
| Billing | `STRIPE_KEY/SECRET/WEBHOOK_SECRET/WEBHOOK_TOLERANCE` |
| Storage | `FILESYSTEM_DISK`, `AWS_*` (S3 bucket) |
| Errors | `SENTRY_LARAVEL_DSN` |
| Abuse | `RECAPTCHA_SITE_KEY/SECRET_KEY` (guest tools) |
| Fleet | `HCLOUD_TOKEN`, `HCLOUD_WEB_BOX_IP`, `CRAWLER_EGRESS_IP` |

## ⚠️ Deployment risks / notes

- **Single box = single point of failure.** Web, queues, scheduler, MariaDB, Redis, Postal
  and the Lighthouse service are all here, and the nightly dump is **on the same disk**.
  RAID survives a disk; it does not survive the machine. Offsite backup is still open
  (`SB_HOST`/`SB_USER` unset — [reference/backups.md](./reference/backups.md)).
- **`APP_ENV=local` on production** (`APP_DEBUG=false`, at least). A stale **cached config**
  under `APP_ENV=local` is exactly what wiped the DB once — see the `CLAUDE.md` header and
  memory `prod-app-env-local-risk`. Never run `artisan optimize`.
- **`FILESYSTEM_DISK=local`** — the default disk is the local filesystem, not S3; features
  that must land in S3 name the disk explicitly. Check before assuming an upload is offsite.
- **Redis is the single store for cache + all queues.** `noeviction` (by default, not by
  config) is correct — do not set `maxmemory` without re-reading that line.
- **PHP must stay 8.3** (8.5 breaks queued-closure serialization), and the host's php *is*
  8.5. Use the wrappers.
- **`docker-compose.worker.yml` / `docker/worker/Dockerfile` are not in the repo** — they
  live on each fleet node. If node provisioning is rebuilt, recreate them from
  [crawler/autoscaling.md](./crawler/autoscaling.md).
