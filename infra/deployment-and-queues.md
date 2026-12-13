# Deployment & queues

> Conceptual topology + the deploy procedure. For the **live inventory** of each box
> (hardware, OS, exact configs, ports, integrations, risks) see
> [server-deployment.md](./server-deployment.md).

## Topology — one box (since 2026-12-13)

```
        ┌──────────────────────────────────────────────────────┐
        │  BOX D — serfix-d, 49.12.86.167 (10.0.1.2 private)   │
        │                                                      │
        │  docker-compose.appstack.yml, network_mode: host      │
        │    ebq-fpm-1        the web app (PHP 8.3)            │
        │    ebq-horizon-1    every queue                      │
        │    ebq-scheduler-1  schedule:work                    │
        │    ebq-fleet-1      fleet/autoscaling jobs           │
        │                                                      │
        │  host: MariaDB 10.11 `ebq_v2` + Redis (127.0.0.1)     │
        │  /var/www/ebq      live tree (bind-mounted)           │
        │  /var/www/ebq-dev  working tree (edit/commit here)    │
        └──────────────────────────────────────────────────────┘
                     │ rsync at boot (code + worker .env)
                     ▼
        ephemeral Hetzner fleet nodes (crawl capacity, autoscaled)
```

Boxes A (`10.0.0.2`), B (`10.0.0.3`) and the Firecrawl box (`10.0.0.4`) were deleted
2026-12-13 — see the Knowledge changelog in [main.md](./main.md).

- **MariaDB 10.11 `ebq_v2`** and **Redis** are on box D's host, reached at `127.0.0.1`
  because every app container runs `network_mode: host` (the DB engine is MariaDB, used
  via Laravel's `mysql` driver). One nightly local-only dump — see
  [reference/backups.md](./reference/backups.md) and the top of `CLAUDE.md`.
- Redis key prefix is `ebq-database-`; cache (locks) add `ebq-cache-`, so a unique
  lock key looks like
  `ebq-database-ebq-cache-laravel_unique_job:App\Jobs\CrawlWebsitePagesJob:crawl-site-8`.

### Fleet-node facts (the former worker box's model, still in use)

Box B is gone, but **ephemeral fleet nodes** are provisioned the same way, so the
facts below still govern them:

- SSH with `/root/.ssh/id_ed25519_worker` as `root` (dedicated deploy key — use this,
  do **not** repurpose other services' credentials).
- A node's `/var/www/ebq` is a **plain copy, not a git repo** — code is rsynced from
  `HCLOUD_WEB_BOX_IP` (now `10.0.1.2`, box D) at boot, not `git pull`.
- Workers run as Docker containers from `docker-compose.worker.yml`, image
  `ebq-worker:8.3`.
- **The containers bind-mount the host's `/var/www/ebq` → `/var/www/ebq`.** So the
  container always runs the host dir's code; a code deploy is "update the host dir +
  restart the containers" — **you do NOT need to rebuild the image** (rebuilding
  without changing the bind-mounted code does nothing; restarting without updating
  the code keeps the old code — that mismatch caused the incident below).

## Queues

| Queue | Runs on | Workers | Notes |
|-------|---------|---------|-------|
| `interactive` | box D | Horizon `supervisor-1` | user-facing, low latency |
| `default` | box D | Horizon `supervisor-1` | mail, misc; mailables (`ShouldQueue`) land here |
| `crawl` | box D **+ fleet nodes** | Horizon `worker-crawl` | the page-fetch pipeline (≤300s jobs) — also runs on every autoscaled ephemeral node ([crawler/autoscaling.md](./crawler/autoscaling.md)) |
| `crawl-finalize` | **box D only** | Horizon `worker-heavy` (`redis-long`) | the long `AnalyzeSiteJob` (≤3600s) — kept off ephemeral nodes so a scale-down drain can't interrupt a finalize |
| `sync` | **box D only** | Horizon `worker-heavy` (`redis-long`) | GA/GSC sync, large imports |
| `content` | box D | Horizon content pool | Content Autopilot writer + images (≤900s) |
| `link-crawl` | box D + fleet nodes | Horizon `worker-crawl` | backlink frontier |

Since 2026-12-13 every queue is drained by `ebq-horizon-1` on box D; the old
"web box never crawls" split is gone. Scaled-up fleet nodes add `crawl` capacity only.

## Deploying a code change

> ⚠️ The 2026-07-17 **staging-first policy is void** — the staging box was rebuilt into
> the Firecrawl server and then deleted. Deploys go **prod-direct**; gate risky work
> behind a feature flag and QA on prod.

1. **Commit and push from `/var/www/ebq-dev`**, then `git pull` in `/var/www/ebq` (the
   live, bind-mounted tree). Build assets in the dev tree — `public/build/` is tracked.
2. **Run migrations:** `art migrate --force`.
3. **No FPM restart.** Box D's FPM container runs `validate_timestamps=On` /
   `revalidate_freq=2`, so the pulled code is served within ~2s. What *does* need a
   step: `art config:cache` if `config/` or `.env` changed, `art route:cache` for
   routes, and `art horizon:terminate` so the long-lived workers reload classes.
   (`art` = artisan inside the live container — see `CLAUDE.local.md`.)
4. **Any running fleet node** (only if the fleet is scaled up): push the code with
   rsync (it's a plain dir, not a repo), clear its cached config, then **stop → start**
   the containers so the long-running `queue:work` processes reload the new classes.
   Usually it is simpler to let the node drain and be replaced — a new node rsyncs
   current code at boot.
   ```bash
   # from box D; 10.0.0.3 below was box B — substitute the node's private IP
   rsync -az --exclude='.env' --exclude='.git/' --exclude='storage/' \
     --exclude='node_modules/' --exclude='vendor/' --exclude='public/build/' \
     --exclude='bootstrap/cache/' --exclude='ebq-wordpress-plugin/' --exclude='ebq-seo-wp/' \
     -e "ssh -i /root/.ssh/id_ed25519_worker" /var/www/ebq/ root@10.0.0.3:/var/www/ebq/
   # on the worker box: restart so queue:work reloads the new classes
   ssh -i /root/.ssh/id_ed25519_worker root@10.0.0.3 \
     'rm -f /var/www/ebq/bootstrap/cache/*.php; \
      docker compose -f /var/www/ebq/docker-compose.worker.yml up -d'
   # if `up -d` doesn't recreate (config unchanged), force the code reload:
   #   docker restart $(docker ps -q --filter name=ebq)
   ```
   > ⛔ **NEVER rsync `bootstrap/cache/` to a fleet node** (the exclude above is
   > load-bearing, not tidiness): on 2026-08-14→16 a shortened rsync shipped box A's
   > `config:cache` output — `REDIS_HOST=127.0.0.1` baked in — onto box B. The cached
   > file silently overrides `.env`, so every crawl/sync worker died on Redis
   > "Connection refused" and 10 new client sites sat uncrawled for two days while
   > queue depth built to 250+ jobs. The `rm -f bootstrap/cache/*.php` step above is
   > the recovery if it ever happens again.
   > ⚠️ **Deleted a file under `app/` or `config/`?** Remove it on the worker box by
   > hand (`ssh … rm <path>`) — this rsync never deletes, and `CodeFingerprint`
   > hashes every php file, so a leftover deleted file makes `ebq:deploy-verify`
   > report STALE CODE forever no matter how often the workers restart (2026-08-23).

   > ⛔ **NEVER add `--delete` to this rsync.** `docker-compose.worker.yml` and
   > `docker/worker/Dockerfile` live **only on the worker box** (not in the repo), so
   > `--delete` wipes them — the containers keep running but you lose the ability to
   > manage/rebuild them. (This happened 2026-06-16; recovered by recreating both from
   > the running image's `docker history`.) Also exclude `ebq-wordpress-plugin/` (its own
   > 581M repo) or every deploy copies it across.
5. **Verify the fleet — run this after every worker-code deploy:**
   ```bash
   php artisan ebq:deploy-verify
   ```
   It dispatches a no-op probe to all 7 queues; each worker answers from **inside
   its own process** with its hostname, resolved Redis/DB host, and a fingerprint
   of its `app/` + `config/` tree, compared against the dispatcher's. Expected
   output — every row `current`, every queue answered by `serfix-d` on redis 127.0.0.1
   (with the fleet scaled down; a scaled-up node answers `crawl` from its own hostname):

   | queue | worker | verdict |
   |---|---|---|
   | interactive, default, content | serfix-d (local) | current |
   | sync, crawl, crawl-finalize, link-crawl | serfix-d (local) | current |

   - `STALE CODE` → that worker never restarted; restart it and re-run.
   - `NO WORKER` → nothing drains that queue at all; jobs are piling up silently.

   This exists because "the files are on the box" and "the workers run them" are
   **different claims**, and the gap between them has bitten twice: the 2026-06-16
   stale-worker orphan incident and the 2026-08-14→16 cached-config outage (two
   days, 250+ queued jobs, 10 client sites uncrawled). A file `grep` on box B
   cannot detect either — only a probe executed by the worker can.

`opcache.enable_cli = 0`, so `artisan` / `tinker` / queue workers compile fresh —
but a long-running `queue:work` process still holds loaded **classes** in memory, so
it must be restarted (or `queue:restart`-signalled) to pick up new class code.
Compiled Blade views are re-checked by mtime, so `view:clear` + a restart is the
safe combo for view changes.

## Split-code deploy gotcha (still live for fleet nodes)

A migration changes the schema instantly for every process. If a **fleet node** is
running an older rsynced copy, it runs old code against the new schema. This bit the
shared-crawl rollout back when box B was permanent, and the same mechanism applies to
any node that is up across a deploy:

- After migrating, the worker box still ran **old** crawl code. It created
  `crawl_runs` keyed by `website_id` (the new schema keys by `crawl_site_id`), so
  the new dashboards couldn't see them.
- Worse, a **uniqueId mismatch** silently broke dispatch: the web box (new code)
  dispatches `CrawlWebsitePagesJob` with `uniqueId = "crawl-site-{id}"`, but the
  worker box (old code) processed it and released the **old** `uniqueId =
  "crawl-website-{websiteId}"`. The new-format lock was never released → every
  subsequent dispatch was de-duplicated by `ShouldBeUnique` and **never queued**.
  Symptom: "crawls not starting" with an empty `crawl` queue and a held lock.

**Rule:** for any change to a queued job's identity/serialization (constructor
args, `uniqueId`), make sure every running fleet node gets the code in the same
deploy, or scale the fleet to zero while the schema/code is mid-migration. To clear a stuck unique lock manually
(what the admin "recrawl" button does):

```php
$uid = (new App\Jobs\CrawlWebsitePagesJob($websiteId))->uniqueId();
foreach ([
  'laravel_unique_job:'.App\Jobs\CrawlWebsitePagesJob::class.':'.$uid,
  'laravel_unique_job:'.App\Jobs\CrawlWebsitePagesJob::class.$uid,
] as $k) { Cache::lock($k)->forceRelease(); }
```
(If `forceRelease` doesn't clear it because the lock came from a *different*
code/uniqueId, delete the key at the Redis level — `redis-cli -n 0 DEL
'<prefixed-key>'` — or just make both boxes run the same code; the lock then
releases normally.)

## Incident postmortem — the shared-crawl rollout (2026-06-16)

What actually happened deploying the shared-crawl rework, and how it was recovered.
Read this before the next cross-box migration.

**Symptom chain:**
1. Migrated the shared DB + reloaded the **web box** only. The **worker box still ran
   old code** (its containers bind-mount its own `/var/www/ebq`, which hadn't been
   rsynced).
2. The migration **cleared all crawl data**, so the old-code worker's scheduler saw
   every domain as "never crawled" and re-crawled them — writing `website_id`-keyed
   rows with `crawl_site_id = NULL` (**orphans**: ~50k pages + ~130k links the new
   read paths ignore).
3. Dispatches appeared to vanish: old code released the **old** `uniqueId`
   (`crawl-website-{id}`) while the web box set the **new** one (`crawl-site-{id}`),
   so the new-format `ShouldBeUnique` lock leaked and de-duped every later dispatch.

**Recovery sequence (what worked):**
1. `docker compose -f /var/www/ebq/docker-compose.worker.yml stop` — halt the bleed.
2. `rsync` the new code web → worker; `rm bootstrap/cache/*.php`; `up -d` to restart
   on new code. Verified: new dispatch → `crawl_site_id`-keyed run.
3. Delete orphan rows (`WHERE crawl_site_id IS NULL`) on the four crawl tables —
   children first (findings, links, then pages, runs).
4. Clear leaked `*unique_job*` cache keys in Redis.
5. The poison **queue backlog** (old batch jobs referencing now-deleted pages) is
   harmless once the pages are gone — the batch jobs no-op on an empty page set; do
   **not** `queue:clear` the shared `sync` queue (it carries unrelated GA/GSC jobs).
6. `ebq:crawl-websites --backfill` to re-crawl every domain once, shared.

**Hardening applied:**
- `CrawlWebsitePagesJob` now wraps the `isCrawling()` check + run creation in a short
  atomic `Cache::lock('crawl-site-start-{id}', 30)`, so two near-simultaneous
  dispatches can't both create a run (the earlier symptom: duplicate concurrent runs
  for one crawl_site). `ShouldBeUnique` alone isn't enough — it only de-dupes
  *queued* jobs, not two already executing.

**Takeaways:**
- For a shared-schema migration, deploy **both boxes**, or stop the worker's `crawl`
  queue *before* migrating, and run `--backfill` *after* both boxes are on new code.
- A queued job's identity (`uniqueId`, constructor args) is part of its wire
  contract — changing it requires both boxes to match or it leaks locks / fails to
  deserialize.

## Sizing / timeouts

- The shared `php8.3-fpm` pool was widened (≈20 workers, `terminate_timeout` 120s)
  after site-wide 504s caused by a small pool + slow synchronous external calls.
- `REDIS_QUEUE_RETRY_AFTER=1320` must stay **above** the longest job timeout
  (`AnalyzeSiteJob` 1200s), on **both** boxes, or long crawls get re-dispatched
  while still running.
- PHP must be **8.3** on both boxes (8.5 breaks queued-closure serialization).
