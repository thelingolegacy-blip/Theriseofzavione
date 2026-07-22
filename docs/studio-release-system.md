# Zavione Studio Release System

Studio Mode stays on for The Rise of Zavione. Every story-world release must feel cinematic, premium, and Industrial Noir while staying static, fast, and free-tier friendly.

## Release stages

1. **Staging** — every change starts in a pull request or preview deployment.
2. **QA Review** — validate links, metadata, routing files, JSON config, asset paths, and mobile layout.
3. **Studio Review** — confirm story-world lighting, typography, panels, cards, motion, and cinematic identity.
4. **Production Deployment** — merge only after validation and review pass.
5. **Monitoring** — watch Vercel Web Analytics, Speed Insights, deployment health, and reported story-route issues.
6. **Iteration** — fixes return to staging, pass QA and Studio Review, then ship.

## Required release gate

Run a static smoke audit before merge. The gate must check JSON config, sitemap URLs, local links/assets, anchor targets, inline script syntax, page titles, and meta descriptions.

## Zavione QA checklist

- Homepage includes canonical metadata, social metadata, Web Analytics, and Speed Insights scripts.
- `404.html`, `manifest.webmanifest`, `robots.txt`, `sitemap.xml`, and `vercel.json` are present.
- Story, Episodes, Books, and Media lanes preserve the Industrial Noir story-world identity.
- Launch capture works without backend credentials.
- No secret, API token, or credential appears in static HTML.
- Mobile and desktop preserve the cinematic story portal layout.

## 48-hour post-launch cycle

- Check pageviews, LCP, CLS, INP, and FCP after production deploy.
- Log any visual, story-lane, interaction, or performance issue against the Zavione world.
- Fix in staging, validate again, review mobile and Studio polish, then redeploy.
