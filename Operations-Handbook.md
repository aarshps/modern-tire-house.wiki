# Operations Handbook

Human-oriented summary of how this project is run (updated after the 2026 maintenance session). **Do not store passwords or commercial pricing here.**

## What this project is

| Item | Detail |
|------|--------|
| Product | Static marketing website for **Modern Tire House SPC** (Oman) |
| Live URL | https://moderntirehouse.com |
| Code | https://github.com/aarshps/modern-tire-house (**public**) |
| Stack | Single-page `home.html` + image assets |
| Hosting | GoDaddy cPanel shared hosting → files in `public_html/` |
| Deploy | GitHub Actions → FTP (manual workflow) |

Footer shows **site version** (e.g. `v1.15`). GitHub **release tags** (e.g. `v1.0.5`) are separate.

## Repository hygiene (important)

This repo is **public**. Confidential material must not live here:

- FTP / cPanel passwords, SSL private keys
- Agency billing, markups, invoices, salaries, internal cost tables

Those belong in a private vault or local private folders—not in git or this wiki.

If secrets were ever committed historically: remove them, rotate passwords, and treat old git history as potentially exposed until purged (private archive / new clean repo).

## Deploy (happy path)

1. Edit and test `home.html` / assets locally.
2. Commit and push to `main`.
3. Create a GitHub Release (tag), or use the **Create Release** workflow.
4. Run **Deploy Website via FTP** with that tag (or latest release).
5. Open the live site and **hard-refresh** (`Ctrl+F5`). Confirm footer version.

### Actions secrets (names only)

| Secret | Purpose |
|--------|---------|
| `FTP_SERVER` | Host or **shared IP** (see below) |
| `FTP_USERNAME` | cPanel special / primary FTP user |
| `FTP_PASSWORD` | cPanel password |

Workflows use **Node 24** action versions (`actions/checkout@v5`, `SamKirkland/FTP-Deploy-Action@v4.4.0`).

### FTP tips learned in practice

1. **`ftp.moderntirehouse.com` may not resolve** on some networks. Use `nslookup moderntirehouse.com` and set `FTP_SERVER` to the **A record IP** if needed.
2. **Special FTP account** password is usually the **cPanel password**. GoDaddy does not show the old password—reset under Hosting → Manage → **Settings** → cPanel Password.
3. Local smoke test: FTP login that lists directories is good; **530** means wrong password.
4. First deploy after secret changes: re-run once if you see a control-socket timeout.

## Site quality bar (current production)

### Performance

- Media was reduced from roughly **~45 MB → ~3 MB** via compression (`scripts/optimize_images.py` in the repo).
- Prefer progressive JPEGs at display size; never re-upload multi‑megabyte camera originals.
- Lazy-load below-the-fold images; keep the favicon tiny; limit web fonts.

### Professional UI

Intentionally **removed** for a calmer B2B feel:

- Scroll animation libraries (AOS)
- Loading splash screens
- Floating decorative elements / mouse parallax
- Typewriter hero titles
- Brand marquees and count-up gimmicks

Keep motion to subtle CSS hovers only.

### Readability / alignment

International web typography practice:

- ~16px base text, line-height ~1.5–1.65
- Long paragraphs constrained (~65 characters measure)
- Shared content width (~72rem) and even section spacing
- Multi-line card and about text **left-aligned**
- Forms with usable touch targets and 16px inputs (mobile)

## Where to read more

| Topic | Page |
|-------|------|
| Deploy detail | [[Deployment]] |
| Speed & before/after numbers | [[Performance]] |
| Structure | [[Project Structure]] |
| Tech stack | [[Technologies]] |
| Fixes | [[Troubleshooting]] |

## Session changelog (high level)

- Public repo cleaned of commercial billing content; agent automation uses skills, not billing docs.
- FTP secrets restored on the current public repo; deploy verified.
- Node 20 deprecation fixed via action upgrades.
- Performance + professional polish + readability alignment shipped through site **v1.15**.

## Website hosting on Vercel (in progress)

- Vercel account/project: https://vercel.com/aarshps/modern-tire-house
- Live preview: https://modern-tire-house.vercel.app
- Repo includes `vercel.json` so `/` serves `home.html`.
- Custom domain `moderntirehouse.com` still requires a **renewed domain** at GoDaddy plus DNS records from Vercel (do not change MX if Professional Email stays on GoDaddy).
- GoDaddy **Web Hosting Starter** can be dropped only after Vercel + DNS are verified.
- Deploy path: push `main` (GitHub integration) and/or `vercel --prod`.