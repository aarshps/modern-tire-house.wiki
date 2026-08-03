# Operations Handbook

Human guide for Modern Tire House digital ops (**updated 2026-08**).  
**No passwords or rupee amounts here.** Confidential finance: private finance repo (owner).

## Product

| Item | Detail |
|------|--------|
| Business | Modern Tire House SPC (Oman) |
| Website | https://moderntirehouse.com |
| Vercel preview | https://modern-tire-house.vercel.app |
| Public code | https://github.com/aarshps/modern-tire-house |

## Architecture

| Piece | Provider | Notes |
|-------|----------|--------|
| Website hosting + HTTPS | **Vercel** | Static site; auto SSL |
| Domain name | **GoDaddy** | Privacy + lock on |
| DNS | **GoDaddy** | A → Vercel; **MX kept for email** |
| Team email (3) | **GoDaddy** Professional Email | sales@, jinesh@, nagandran@ |
| Old cPanel Web Hosting | **Removed** | Do not re-add unless leaving Vercel |

### Why this split
Static brochure sites do not need paid shared hosting. Domain and mailbox renewals stay at GoDaddy. Web deploys from GitHub → Vercel.

## Deploy website

1. Edit `home.html` / assets; test locally.  
2. Push `main` (Vercel usually auto-deploys).  
3. Hard-refresh the live domain; check footer version.  

Optional CLI: `vercel --prod` while logged in as aarshps.  
Config: `vercel.json` serves `/` from `home.html`.

## Renewals (owner process)

| What | Where | Rough next window |
|------|--------|-------------------|
| Domain | GoDaddy | Before **Aug 2027** |
| Emails ×3 | GoDaddy | Before **Sep 2027** |
| Web hosting | — | N/A (Vercel) |

- **Auto-Renew is intentionally off** — use **Varisankya** (or calendar) reminders.  
- **Muthal** holds formal accounts.  
- Client invoices and GoDaddy receipts live in the **private finance** repo, not this wiki.  
- Early planning estimate (~33k) was a draft; use the official invoice on file in finance.

## SSL / security (plain language)

- Site HTTPS: **automatic on Vercel**.  
- Older manual ZeroSSL/cPanel installs are **legacy** (archives kept privately).  
- Client “security suite” packaging is a **billing** topic, not a public wiki price list.

## Site quality bar

- Compress images before upload; avoid multi‑MB originals.  
- No flashy scroll libraries, loading splash, typewriter hero, floating ornaments.  
- Readable type: comfortable line length and spacing; left-align long body text on cards.

## Client-facing language (Ajyal branding)

Anything the **client** sees (email, WhatsApp, invoices, quotes) must use **Ajyal service names**, not backend vendors:

| Client-facing name | What it covers (for your understanding only) |
|--------------------|-----------------------------------------------|
| **Ajyal Digital Identity Management** | Domain (`moderntirehouse.com`) |
| **Ajyal Cloud Infrastructure** | Website hosting / servers |
| **Ajyal Encrypted Security Suite** | Website security / HTTPS trust packaging |
| **Enterprise Communication Licenses** | Professional email (3 users) |

Do **not** mention GoDaddy, Vercel, cPanel, or certificate vendors in client messages.  
Completion updates should describe the **full billed package** as renewed/fulfilled, plus performance improvements when relevant.  
Exact amounts belong on the formal invoice (and private finance records)—prefer not to post totals in group chats.

## Confidentiality

| Public | Private |
|--------|---------|
| Code, this wiki, non-financial agent skills | Invoices, receipts CSV, confirmations, SSL private keys, markups |

## Related

[[Deployment]] · [[Performance]] · [[Troubleshooting]] · [[Project Structure]]
