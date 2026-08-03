# Deployment

## Primary: Vercel

| Item | Value |
|------|--------|
| Dashboard | https://vercel.com/aarshps/modern-tire-house |
| Alias | https://modern-tire-house.vercel.app |
| Production domain | https://moderntirehouse.com |
| Repo config | `vercel.json` (`/` → `/home.html`) |

### Deploy steps
1. Push to `main` on GitHub.  
2. Confirm green deploy in Vercel.  
3. Hard-refresh live site; check footer version.

### DNS (GoDaddy)
- Apex **A** records → IPs shown by Vercel domain settings.  
- **Leave MX / email records** for Professional Email.  
- Domain must stay renewed at GoDaddy.

## Legacy FTP / cPanel

**Not used in normal operations (2026-08+).**  
Web Hosting Starter was **deleted**. GitHub Actions FTP workflows are legacy only.

## Related

[[Operations Handbook]] · [[Performance]]
