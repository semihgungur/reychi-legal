# Reychi Legal — GitHub Pages

A lightweight, responsive legal-documentation site for the Reychi Discord bot. Built with plain HTML and CSS; no build tools, packages, JavaScript framework or external font dependency are required.

## Files

```text
.
├── index.html          # Legal hub
├── terms.html          # Terms of Service
├── privacy.html        # Privacy Policy
├── 404.html            # Custom not-found page
├── .nojekyll           # Disable Jekyll processing
└── assets/
    ├── favicon.svg
    └── style.css
```

## Publish with GitHub Pages

1. Create a **public** repository named `reychi-legal` under the GitHub account that should own the site.
2. Upload the contents of this folder to the **repository root**. Do not upload the enclosing folder as a nested directory. `index.html` must be at the top level.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/(root)`, then save.
6. Wait for the Pages deployment workflow to finish successfully in the **Actions** tab.
7. Open and test all three URLs:
   - `https://YOUR-USERNAME.github.io/reychi-legal/`
   - `https://YOUR-USERNAME.github.io/reychi-legal/terms.html`
   - `https://YOUR-USERNAME.github.io/reychi-legal/privacy.html`

For the GitHub account `semihgungur`, the expected URLs are:

- `https://semihgungur.github.io/reychi-legal/`
- `https://semihgungur.github.io/reychi-legal/terms.html`
- `https://semihgungur.github.io/reychi-legal/privacy.html`

## Before publishing the Privacy Policy

The Privacy Policy is deliberately written without invented storage periods, infrastructure vendors or claims about data deletion. The operator must compare it with the actual bot implementation and confirm, at minimum:

- Which Discord events and message fields the bot reads, including whether message content is processed for spam/link detection.
- Which identifiers, settings, moderation records and logs are written to persistent storage.
- Where the database, logs and backups are hosted, who can access them, and whether providers process data on the operator's behalf.
- How long each data category is kept and how deletion requests are handled, including backups.
- What happens to stored server data when the bot is removed from a server.
- A reliable support/privacy contact route. The current text points users to the support channel linked from the official bot listing, where available.

Update the policy so that it accurately describes the live bot. Do not publish a retention period or deletion guarantee unless the implementation actually enforces it.

## Discord Developer Portal

After GitHub Pages is live, set the application URLs to:

- **Terms of Service URL:** `https://semihgungur.github.io/reychi-legal/terms.html`
- **Privacy Policy URL:** `https://semihgungur.github.io/reychi-legal/privacy.html`

Use the URLs that match your actual GitHub username and repository name if either differs.

## Updating the site

Edit the relevant HTML file and commit the change to `main`. GitHub Pages will redeploy automatically. Shared styling lives in `assets/style.css`.
