# ArtisanROM · AstraQuant

**Moniker:** **AstraQuant** — custom public build lineage for Samsung **Exynos 990** targets (primary: **SM-G988B** Galaxy S20 Ultra).

This repository documents and ships **your** ArtisanROM-based work under a distinct name so it is not confused with upstream [ArtisanROM/ArtisanROM](https://github.com/ArtisanROM/ArtisanROM).

**Fork policy — bugs:** We are **just a fork** and **share bugs with upstream**. Report and follow ROM issues on **[ArtisanROM Issues](https://github.com/ArtisanROM/ArtisanROM/issues)** so nothing is duplicated. Use **this repo’s Issues** only for problems **specific to AstraQuant** (see [docs/BUGS.md](docs/BUGS.md)).

## Upstream

- **ArtisanROM Quant** — https://github.com/ArtisanROM/ArtisanROM  
- Licensed under **GPL-3.0** (see [LICENSE](LICENSE)). Any fork or redistribution must comply with that license and retain appropriate copyright and source notices.

## Scope

- **Device focus:** Samsung Galaxy S20 Ultra **SM-G988B** / **SM-G988B/DS** (Exynos 990), codename family aligned with community trees (e.g. **z3s** on AOSP-style ROMs).
- **Stack:** OneUI-style firmware built via **UN1CA / ArtisanROM** workflow unless you document otherwise here.

## Repository layout

| Path | Purpose |
|------|---------|
| `releases/` | Optional: flashable zips / Odin packs you publish (see `.gitignore` — large binaries usually excluded). |
| `docs/` | Notes, changelogs, install steps for **AstraQuant** builds. |
| `patches/` | Optional: patches you apply on top of upstream (smali, overlays, vendor). |

Edit this README when you publish your first build (version, changelog link, Telegram/XDA).

## Rename the moniker

Replace **AstraQuant** everywhere (repo folder name, README title) if you prefer another codename. The intended **GitHub repo slug** for this project is **`astraquant`** (see Publish section).

## CI (GitHub Actions)

Workflow [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs on **push** / **pull_request** to `main` (and `master`) and via **workflow_dispatch**. It checks that core files exist.

**GitHub repository name:** **`astraquant`** ([mnbreno/astraquant](https://github.com/mnbreno/astraquant)).

[![CI](https://github.com/mnbreno/astraquant/actions/workflows/ci.yml/badge.svg)](https://github.com/mnbreno/astraquant/actions/workflows/ci.yml)

**Dependabot** ([`.github/dependabot.yml`](.github/dependabot.yml)) opens weekly PRs to bump Action versions.

## Publish this repo on GitHub (public)

From this directory (requires [GitHub CLI](https://cli.github.com/) `gh` and `gh auth login`):

```bash
gh repo create astraquant --public --source=. --remote=origin --push --description "ArtisanROM AstraQuant — Exynos 990 / SM-G988B fork docs & CI"
```

If the repo already exists and only `origin` is missing:

```bash
git remote add origin https://github.com/mnbreno/astraquant.git
git push -u origin main
```

Manual alternative: GitHub → **New repository** → name **`astraquant`** → **Public** → without README, then add `origin` and push as above.

## Disclaimer

```
Your warranty may be void. You flash custom firmware at your own risk.
```
