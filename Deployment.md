# Deployment

Modern Tire House uses **manual** GitHub Actions workflows for release and FTP deploy to GoDaddy cPanel.

## Workflows

### Deploy Website via FTP (`deploy.yml`)

- **Trigger:** workflow_dispatch (Actions UI or `gh workflow run`)
- **Input:** optional `version` tag (else latest GitHub Release)
- **Action:** sync repo files to server `public_html/`
- **Runtime actions:** `actions/checkout@v5`, `SamKirkland/FTP-Deploy-Action@v4.4.0` (**Node 24**)

### Create Release (`release.yml`)

- **Trigger:** workflow_dispatch
- Optional custom tag/name; otherwise auto-increments patch version
- Uses `actions/checkout@v5`

## Secrets (configure once per repo)

Repository → **Settings** → **Secrets and variables** → **Actions**:

| Secret | Notes |
|--------|--------|
| `FTP_SERVER` | Hostname **or** shared hosting IP |
| `FTP_USERNAME` | cPanel / Special FTP username |
| `FTP_PASSWORD` | cPanel password (reset in GoDaddy if unknown) |

### Finding FTP details (GoDaddy)

1. [My Products](https://account.godaddy.com/products) → **Web Hosting** → **Manage**
2. **FTP Manager** (or cPanel → FTP Accounts)
3. Special FTP account → **Configure FTP Client** / Manual Settings  
   - Server may be listed as `ftp.yourdomain.com`  
   - If that name does not resolve, use the site’s IP from `nslookup yourdomain.com`
4. Password: Hosting dashboard → **Settings** → change **cPanel Password** (this updates primary FTP)

## Standard release path

1. Merge/push to `main`
2. Create a Release tag
3. Run **Deploy Website via FTP** with that tag
4. Visit https://moderntirehouse.com and hard-refresh
5. Confirm footer **site version** matches the intended UI release

CLI example:

```bash
gh release create v1.0.x --title "Release v1.0.x" --generate-notes --target main
gh workflow run "Deploy Website via FTP" --ref main -f version=v1.0.x
```

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| DNS / could not resolve FTP host | Set `FTP_SERVER` to shared IP from `nslookup` |
| 530 Access denied | Reset cPanel password; update `FTP_PASSWORD` |
| Workflow timeout on FTP | Re-run job; confirm host allows FTP from GitHub runners |
| Site looks old after deploy | Hard-refresh (`Ctrl+F5`); check asset `?v=` query on files |
| “Node.js 20 is deprecated” | Ensure checkout v5+ and FTP-Deploy-Action v4.4.0+ |

## Related

- [[Operations Handbook]] — full operator summary  
- [[Performance]] — weight and load expectations  
- [[Troubleshooting]] — general site issues  
