# DEAD FREQUENCY — Official Website

Static analog-horror landing page for DEAD FREQUENCY. Built for GitHub Pages; no backend, build step, or paid hosting required.

## Publish with GitHub Pages (one-time setup)
1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. The workflow at `.github/workflows/pages.yml` deploys the site automatically on every push to `main`.
4. Check the **Actions** tab for the deployment result. The expected URL is:
   https://reng1n.github.io/DEAD-FREQUENCY-WEBSITE/

## Content
- Responsive Russian / English interface.
- Analog-horror visuals, CRT scanlines, subtle noise and reduced-motion support.
- Story, feature, gallery and download sections.
- Download buttons intentionally remain disabled until real release assets are available.

## Add real downloads
Publish game builds in GitHub **Releases**. Then edit the three platform links in `index.html` and remove the `disabled` class and `aria-disabled` attribute. Do not publish placeholder links as downloads.

## Replace gallery placeholders
Replace the three `.shot` blocks with real screenshots when available. Keep game details and release status accurate.
