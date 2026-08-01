# Deployment and Workflows

Modern Tire House SPC uses GitHub Actions for automated deployment and maintenance workflows.

## GitHub Actions Workflows

The project uses two main GitHub Actions workflows located in `.github/workflows/`:

### 1. Deploy Website via FTP (`deploy.yml`)

This workflow deploys the website files to the cPanel hosting environment via FTP.

**Trigger**: Manual (workflow_dispatch)

**Inputs**:
- `version`: Tagged version to deploy (optional)

**Process**:
1. Checks out the code from the specified version or main branch
2. If no version is specified, fetches the latest release
3. Syncs files to the cPanel server using FTP

**Actions (Node 24 runtimes)**:
- `actions/checkout@v5`
- `SamKirkland/FTP-Deploy-Action@v4.4.0`

**Secrets Required**:
- `FTP_SERVER`: FTP server address (hostname or shared hosting IP)
- `FTP_USERNAME`: FTP username
- `FTP_PASSWORD`: FTP password

### 2. Create Release (`release.yml`)

This workflow creates a new GitHub release with auto-generated version numbers.

**Trigger**: Manual (workflow_dispatch)

**Inputs**:
- `release_tag`: Tag for the new release (optional)
- `release_name`: Name for the new release (optional)

**Process**:
1. Checks out the repository with full history
2. Gets the last tag to determine the next version number
3. Auto-generates a tag if none is provided (incrementing patch version)
4. Auto-generates a release name if none is provided
5. Creates a new GitHub release with auto-generated release notes

**Actions (Node 24 runtimes)**:
- `actions/checkout@v5`

## Deployment Process

To deploy the website:

1. **Make Changes**: Update the `home.html` file or other assets as needed
2. **Commit Changes**: Commit and push changes to the `main` branch
3. **Create Release**: Run the "Create Release" workflow to tag the new version
4. **Deploy**: Run the "Deploy Website via FTP" workflow, optionally specifying the version to deploy
5. **Verify**: Open https://moderntirehouse.com and confirm the footer version and key content look correct (hard-refresh if the browser caches assets)

## Manual Deployment

If needed, you can also deploy manually:

1. Connect to the cPanel hosting via FTP
2. Upload the updated files to the `public_html/` directory
3. Hard-refresh the live site (or clear local browser cache) and confirm the deployment

## Versioning

The project follows semantic versioning (SemVer):
- MAJOR version for incompatible changes
- MINOR version for new functionality
- PATCH version for bug fixes

The "Create Release" workflow automatically increments the PATCH version if no specific tag is provided.

## Environment Variables

The following environment variables and secrets are used in the workflows:

- `GITHUB_TOKEN`: Automatically provided by GitHub for release creation
- `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`: Required by the Deploy Website via FTP workflow

## Troubleshooting

If deployment fails:

1. Check that all required FTP secrets are configured in the GitHub repository settings
2. Verify that the FTP credentials are correct and can write to `public_html/`
3. If the FTP hostname does not resolve, set `FTP_SERVER` to the shared hosting IP instead
4. Check the workflow logs for specific error messages
5. Test manual FTP deployment to isolate issues

### Node.js runner deprecations

GitHub Actions JavaScript actions must target a supported Node runtime. This repository uses **Node 24** action releases (`actions/checkout@v5`, `SamKirkland/FTP-Deploy-Action@v4.4.0`) so deploys are not forced off deprecated Node 20 runtimes.