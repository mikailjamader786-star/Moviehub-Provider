# Moviehub Providers

QuickJS provider repository for **Moviehub-Provider** covering movies, web series, and anime with automated domain health checks and syncing via GitHub Actions.

## Repository Manifest

Import this `repo.json` URL:

```text
https://raw.githubusercontent.com/mikailjamader786-star/Moviehub-Provider/main/repo.json
```

## Included Providers (11)

### Anime (6)

| Provider | ID | Version | Language | Script |
| :--- | :--- | :---: | :---: | :--- |
| **AnimeSalt** | `animesalt` | `2.1.0` | `multi` | [`providers/animesalt.js`](providers/animesalt.js) |
| **AnimeSky** | `animesky` | `1.0.0` | `multi` | [`providers/animesky.js`](providers/animesky.js) |
| **WatchAnimeWorld** | `watchanimeworld` | `1.0.0` | `multi` | [`providers/watchanimeworld.js`](providers/watchanimeworld.js) |
| **Anikoto** | `anikoto` | `1.0.3` | `en` | [`providers/anikoto.js`](providers/anikoto.js) |
| **RareAnimes** | `rareanimes` | `1.0.3` | `multi` | [`providers/rareanimes.js`](providers/rareanimes.js) |
| **AniDream** | `anidream` | `1.0.1` | `en` | [`providers/anidream.js`](providers/anidream.js) |

### Movies & Web Series (5)

| Provider | ID | Version | Language | Script |
| :--- | :--- | :---: | :---: | :--- |
| **MovieBox** | `movieboxwatch` | `1.1.0` | `multi` | [`providers/movieboxwatch.js`](providers/movieboxwatch.js) |
| **MoviesDrive** | `moviesdrive` | `1.0.3` | `multi` | [`providers/moviesdrive.js`](providers/moviesdrive.js) |
| **HDPlay4u** | `hdplay4u` | `1.0.2` | `multi` | [`providers/hdplay4u.js`](providers/hdplay4u.js) |
| **HDHub4u** | `hdhub4u` | `2.2.1` | `multi` | [`providers/hdhub4u.js`](providers/hdhub4u.js) |
| **PvrPlay** | `pvrplay` | `1.0.0` | `multi` | [`providers/pvrplay.js`](providers/pvrplay.js) |

## Folder Structure

```text
.
├── .github/
│   └── workflows/
│       ├── check-urls.yml
│       ├── health-monitor.yml
│       └── sync-urls.yml
├── providers/
│   ├── anidream.js
│   ├── anikoto.js
│   ├── animesalt.js
│   ├── animesky.js
│   ├── hdhub4u.js
│   ├── hdplay4u.js
│   ├── movieboxwatch.js
│   ├── moviesdrive.js
│   ├── pvrplay.js
│   ├── rareanimes.js
│   └── watchanimeworld.js
├── scripts/
│   ├── check-urls.js
│   ├── health-check.js
│   └── sync-domains.js
├── README.md
├── repo.json
└── urls.json
```

## Automated Domain Sync & Health Monitoring

- **`urls.json`**: Active base domains and fallback mirrors for all 11 providers.
- **`scripts/check-urls.js`**: Probes provider domains with a 7s timeout, follows safe redirects/fallbacks, updates `urls.json` in `--apply` mode, and runs `sync-domains.js`.
- **`scripts/sync-domains.js`**: Updates `DEFAULT_BASE_URL` in each provider script, bumps patch versions in both the script and `repo.json`, and validates JavaScript syntax via `node --check`.
- **`scripts/health-check.js`**: Deep live check (`Home -> Details -> Stream`) with CI IP-block separation (`--ci`) so datacenter IP blocks do not cause false death alerts.
- **`.github/workflows/check-urls.yml`**: Runs on an off-peak IST schedule (`33 2,14 * * *` — 8:03 AM & 8:03 PM IST).
- **`.github/workflows/health-monitor.yml`**: Runs on an off-peak IST schedule (`47 2,14 * * *` — 8:17 AM & 8:17 PM IST) with GitHub Issue alerts and optional Telegram notifications.
- **`.github/workflows/sync-urls.yml`**: Runs on pushes to `urls.json` to keep provider scripts and `repo.json` synchronized.

### Manual CLI Usage

```bash
# Check provider domain health (dry-run)
node scripts/check-urls.js

# Run deep live health check
node scripts/health-check.js --ci

# Update a provider domain manually and sync script + repo.json
node scripts/sync-domains.js --set animesalt https://animesalt.pw
```

## Disclaimer

This repository contains JavaScript metadata and stream-extraction scripts only. No media files or videos are hosted or distributed here.
