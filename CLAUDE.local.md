# Local environment notes — box D (`serfix-d`, 49.12.86.167)

Everything runs on **one dedicated server** now. Boxes A (`10.0.0.2`), B
(`10.0.0.3`) and the Firecrawl box (`10.0.0.4`) were deleted 2026-12-13. Any doc
that says "web box / worker box", `rsync` to `10.0.0.3`, or "staging box" is
describing a topology that no longer exists.

## Two checkouts — know which one you are in

| Path | What it is |
|---|---|
| `/var/www/ebq` | **LIVE tree.** The app containers bind-mount it. Keep it clean — only `git pull` touches it. |
| `/var/www/ebq-dev` | **Working tree.** Edit, test, build, commit and push here. |

## opcache: on box D code changes go live in ~2 seconds (this REVERSED)

Box A ran FPM on the host with `opcache.validate_timestamps = 0`, so a full
`systemctl restart php8.3-fpm` was mandatory and a graceful reload did nothing.
**That is no longer true.** Box D runs FPM in Docker (`ebq-app:8.3`,
`network_mode: host`) and `docker exec ebq-fpm-1 php -i` reports:

    opcache.enable => On
    opcache.validate_timestamps => On
    opcache.revalidate_freq => 2

So a `.php` edit under `/var/www/ebq` is picked up within ~2s with **no restart**.

**The consequence is the reason for the dev tree:** an uncommitted edit in the
LIVE tree *self-deploys*. There is no restart gate to catch a half-finished
change. Never edit `/var/www/ebq` directly.

What opcache does *not* cover — these still need an explicit step:

- `config/*` or `.env` → `art config:cache` (prod runs a **cached** config, so an
  edit alone changes nothing). Never `artisan optimize` — see the DB-safety
  header in `CLAUDE.md`.
- `routes/*` → `art route:cache`.
- queue/job code → `art horizon:terminate` (long-lived workers hold old classes).
- changing php ini / rebuilding the image → `docker restart ebq-fpm-1`.

## PHP on this box: never use the host binary

Host php is **8.5** (Ubuntu 26.04 ships no 8.3). The app requires **8.3** — 8.5
breaks queued-closure serialization. The only 8.3 is inside `ebq-app:8.3`.
Wrappers in `/usr/local/bin`:

| Command | Runs |
|---|---|
| `pdev` | php 8.3 in `/var/www/ebq-dev` |
| `artdev` | `artisan` in `/var/www/ebq-dev` |
| `composer-dev` | composer in `/var/www/ebq-dev` |
| `art` | `artisan` inside the **live** container — what prod actually runs |

All of them use `--network host`, because the app `.env` points DB and Redis at
`127.0.0.1`.

⚠️ **`/var/www/ebq-dev/.env` is a copy of production's.** `artdev` and `pdev`
read and write the **production** database (`ebq_v2`) and the **production**
Redis queues. The dev tree is isolated in *code*, not in *data*. Re-read the
DB-safety header in `CLAUDE.md` before any command that writes.

## Node / assets

`node` 22 and `npm` are on the host (no container needed). `public/build/` is
**tracked in git** (114 files) — build in the dev tree, commit the output, and
the live tree gets it from `git pull`. The live tree has no `node_modules`.

## Deploying

```bash
cd /var/www/ebq-dev
# edit, npm run build if assets changed, commit
git push origin staging
git checkout main && git merge --ff-only staging && git push origin main && git checkout staging

cd /var/www/ebq
git pull
art migrate --force          # only if there are new migrations
art config:cache             # only if config/.env changed
art horizon:terminate        # only if queue/job code changed
```

No FPM restart step. No rsync step. No staging box.
