# Live 3I/ATLAS Info — Starter Site (GoDaddy-ready)

This repo powers the public site for **live3iatlasinfo.com**. It includes a GitHub Action that fetches trusted feeds every ~10 minutes and updates `updates.json` automatically.

## Quick Start

1. Upload all files in this folder to your GitHub repository (root).
2. Enable **GitHub Pages**: Settings → Pages → *Deploy from a branch* → `main` / `/ (root)`.
3. Keep the included `CNAME` file at repo root with: `live3iatlasinfo.com`.
4. In **GoDaddy**: Domains → DNS → Add the following records:

### GoDaddy DNS

**Apex (root) domain** `live3iatlasinfo.com`  
Add **four A records** (Host `@`):
- 185.199.108.153
- 185.199.109.153
- 185.199.110.153
- 185.199.111.153

**www subdomain**  
Add a **CNAME**:
- Host: `www`
- Points to: `dcdwcdc777.github.io`

> If GoDaddy asks for TTL, leave default. Propagation can take minutes to a couple of hours.

## Auto Updates (no coding)

- Workflow file: `.github/workflows/auto_update.yml`
- Script: `scripts/fetch_feeds.py` (Python; uses `feedparser`)
- Runs every 10 minutes, only posts **authoritative** sources (NASA/ESA/NOIRLab/arXiv) that match **3I/ATLAS** keywords.

## Edit the site

- Home page: `index.html`
- Styles: `styles.css`
- The **Latest Updates** list and ticker load from `updates.json` which updates automatically.

---

© 2025 Live 3I/ATLAS Info
