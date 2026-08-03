# Deployment

## Primary: Vercel

| Item | Value |
|------|--------|
| Dashboard | https://vercel.com/aarshps/modern-tire-house |
| Production | https://modern-tire-house.vercel.app |
| Custom domain | https://moderntirehouse.com |
| Config in repo | `vercel.json` (`/` → `/home.html`) |

### Steps

1. Merge/push to `main` on GitHub (integration usually builds automatically).  
2. Confirm deployment succeeded in the Vercel dashboard.  
3. Open the live domain and hard-refresh (`Ctrl+F5`).  
4. Check footer site version.

### CLI (optional)

```bash
cd modern-tire-house
vercel login          # once
vercel --prod --yes
```

### Custom domain / DNS

1. Domain must be active at **GoDaddy**.  
2. In Vercel: Project → Settings → Domains.  
3. At GoDaddy DNS, set **A** records for `@` to the IPs Vercel shows.  
4. **Do not remove MX** records used by Professional Email.  
5. Run verification until Vercel reports valid configuration.

## Legacy: GitHub Actions FTP (obsolete for normal use)

Workflows `deploy.yml` / `release.yml` targeted GoDaddy **cPanel**. That **Web Hosting Starter** product was **removed** in 2026 after the Vercel cutover. Do not use FTP deploy unless hosting is purchased again.

If revived: secrets `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`; actions `checkout@v5` and `FTP-Deploy-Action@v4.4.0` (Node 24).

## Versioning

- **Site version:** footer in `home.html` (e.g. v1.15).  
- **Git tags:** optional release labels for history.

## Related

[[Operations Handbook]] · [[Performance]] · [[Troubleshooting]]
