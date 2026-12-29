# Moviehub Providers

QuickJS provider repository for **Moviehub-Provider** with automated domain health checks and syncing via GitHub Actions.

## Repository Manifest

Import this `repo.json` URL:

```text
https://raw.githubusercontent.com/mikailjamader786-star/Moviehub-Provider/main/repo.json
```

## Included Providers

| Provider | ID | Version | Type | Language | Script |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **AnimeSalt** | `animesalt` | `2.0.0` | `anime` | `multi` | [`providers/animesalt.js`](providers/animesalt.js) |
| **Anikoto** | `anikoto` | `1.0.3` | `anime` | `en` | [`providers/anikoto.js`](providers/anikoto.js) |
| **RareAnimes** | `rareanimes` | `1.0.3` | `anime` | `multi` | [`providers/rareanimes.js`](providers/rareanimes.js) |
| **AniDream** | `anidream` | `1.0.1` | `anime` | `en` | [`providers/anidream.js`](providers/anidream.js) |
| **MovieBox** | `movieboxwatch` | `1.1.0` | `movie` | `multi` | [`providers/movieboxwatch.js`](providers/movieboxwatch.js) |

## Folder Structure

```text
.
├── .github/
│   └── workflows/
│       ├── check-urls.yml
│       └── sync-urls.yml
├── providers/
│   ├── anidream.js
│   ├── anikoto.js
│   ├── animesalt.js
│   ├── movieboxwatch.js
│   └── rareanimes.js
├── scripts/
│   ├── check-urls.js
│   └── sync-domains.js
├── README.md
├── repo.json
└── urls.json
```

## Automated Domain Sync

- **`urls.json`**: Active base domains and fallback mirrors for all 5 providers.
- **`scripts/check-urls.js`**: Probes provider domains with a 7s timeout, follows safe redirects/fallbacks, updates `urls.json` in `--apply` mode, and runs `sync-domains.js`.
- **`scripts/sync-domains.js`**: Updates `DEFAULT_BASE_URL` in each provider script, bumps patch versions in both the script and `repo.json`, and validates JavaScript syntax via `node --check`.
- **`.github/workflows/check-urls.yml`**: Runs every 12 hours (or manually) to verify and auto-update working domains.
- **`.github/workflows/sync-urls.yml`**: Runs on pushes to `urls.json` to keep provider scripts and `repo.json` synchronized.

### Manual CLI Usage

```bash
# Check provider domain health (dry-run)
node scripts/check-urls.js

# Update a provider domain manually and sync script + repo.json
node scripts/sync-domains.js --set anikoto https://anikototv.bz
```

## Disclaimer

This repository contains JavaScript metadata and stream-extraction scripts only. No media files or videos are hosted or distributed here.
