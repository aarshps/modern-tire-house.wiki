# Operations Handbook

Human guide for Modern Tire House web/email operations (updated **2026-08**).  
**Do not put passwords or payment amounts in this wiki.** Money details: private finance repo (owner only).

## What this is

| Item | Detail |
|------|--------|
| Client site | **Modern Tire House SPC** (Oman) |
| Live URL | https://moderntirehouse.com |
| Vercel alias | https://modern-tire-house.vercel.app |
| Public code | https://github.com/aarshps/modern-tire-house |
| Site type | Static single page (`home.html` + images) |

Footer **site version** (e.g. v1.15) is separate from git **release tags**.

## Architecture (current)

```
GoDaddy                          Vercel
├── Domain registration          └── Static site hosting + SSL
├── DNS (A → Vercel; MX → mail)
└── Professional Email ×3
     (sales@, jinesh@, nagandran@)
```

| Piece | Provider | Notes |
|-------|----------|--------|
| Website | **Vercel** | Project under aarshps; GitHub connected |
| Domain | **GoDaddy** | Renew manually; Auto-Renew preferred **Off** |
| Email | **GoDaddy** Pro Light ×3 | Renew manually |
| cPanel Web Hosting | **Removed** | Do not repurchase unless abandoning Vercel |

### DNS rules

- **A records** for `@` point at **Vercel** (IPs from Vercel domain settings / `vercel domains verify`).
- **Keep MX and email-related records** so Professional Email keeps working.
- Changing web hosting must not wipe mail DNS.

## Deploy the website

1. Change and test locally (`home.html` / assets).
2. Push to **`main`** on GitHub (Vercel usually auto-deploys).
3. Or run `vercel --prod` from a machine logged into Vercel CLI as **aarshps**.
4. Hard-refresh https://moderntirehouse.com and confirm footer version.

`vercel.json` makes `/` serve `home.html`.

Legacy **FTP → cPanel** workflows may still exist in the repo but **hosting was deleted** — treat FTP as obsolete unless cPanel is bought again.

## Renewals (high level)

| Product | Where | Typical next window |
|---------|--------|---------------------|
| Domain | GoDaddy | Before **Aug 2027** |
| Emails ×3 | GoDaddy | Before **Sep 2027** |
| Hosting | — | N/A on Vercel |

- Owner uses **Varisankya** for reminders and **Muthal** for account books.
- **Auto-Renew:** intentionally **off** unless the owner changes policy.
- Exact rupee amounts, confirmation numbers, and invoices are **not** in this wiki.

## Site quality bar

### Performance
- Keep images compressed (repo script `scripts/optimize_images.py`).
- Avoid multi‑MB originals; lazy-load below the fold.

### Professional UI
Avoid: AOS, loading splash, floating decorations, typewriter hero, logo marquees, count-up stats. Soft CSS hovers only.

### Readability
~16px body, comfortable line-height, limited measure for long text, consistent page width/gutters, left-aligned multi-line card copy.

## Confidentiality

| Public | Private |
|--------|---------|
| Site code, wiki, agent skills (no money) | Finance repo, invoices, GoDaddy receipts, markups |

If unsure whether a number is confidential, put it only in the private finance repo.

## Related wiki pages

- [[Deployment]] — deploy detail  
- [[Performance]] — weight / UX bar  
- [[Troubleshooting]]  
- [[Project Structure]]  
