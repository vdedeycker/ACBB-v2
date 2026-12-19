# Change 029: Custom Domain Preparation

## Date

2026-12-19


## Objective

Prepare the Astro website for a future move from the GitHub Pages repository
URL to the OVHcloud-managed custom domain, without changing the current
deployment, DNS, or GitHub Pages settings.

Current URL: `https://vdedeycker.github.io/ACBB-v2/`

Target URL: `https://acbb-athletisme.be/`


## Changes

Centralized the custom-domain origin in Astro configuration while preserving
the current GitHub Pages origin and repository base when
`ASTRO_DEPLOY_TARGET=github-pages`.

No deployment workflow, internal link, component, asset, helper, DNS setting,
or CNAME file was changed.


## Files Affected

### Created

- `docs/changes/029-custom-domain-preparation.md`

### Modified

- `astro.config.mjs`

### Deleted

None.


## Technical Implementation

When `ASTRO_DEPLOY_TARGET=github-pages`, Astro continues to use
`https://vdedeycker.github.io` with base `/ACBB-v2`. For local builds and
custom-domain builds, it uses `https://acbb-athletisme.be` with base `/`.
Astro's normal local development server remains at `http://localhost:4321/`.

`src/utils/sitePath.ts` was left unchanged. It uses Astro's
`import.meta.env.BASE_URL` to prefix root-relative local paths: the GitHub
Pages build retains `/ACBB-v2`, and root-base builds use `/`. Internal routes,
images, portraits, the logo, affiliation documents, club presentation,
posters, competition flyer, and institutional PDFs remain in their existing
locations.

The GitHub Actions workflow remains unchanged. It still deploys only from
`main`, supports manual execution, and uses the existing Astro and GitHub
Pages actions. Its `ASTRO_DEPLOY_TARGET=github-pages` setting means the
currently published repository URL remains functional until a separately
coordinated cutover.

For the future cutover, configure the GitHub Pages custom domain, configure
the apex-domain DNS records with OVHcloud, allow DNS propagation, verify
HTTPS, and then switch the production build to the custom-domain target.
Check old GitHub Pages links during that migration: existing deep links
contain `/ACBB-v2/`, and preservation of that path prefix must not be assumed.
These external configuration and migration steps were not performed here.

Astro's GitHub Pages guide includes a `public/CNAME` step for custom domains.
GitHub's documentation specifically says CNAME files are ignored and not
required for custom GitHub Actions workflows; this project uses that workflow,
so no CNAME file was created.


## Validation

- `npm run build` succeeded with the normal local environment.
- The GitHub Pages build with `ASTRO_DEPLOY_TARGET=github-pages` succeeded.
- The custom-domain build with `ASTRO_DEPLOY_TARGET=custom-domain` succeeded.
- Each build generated all nine routes; generated root-relative links resolved
  to output files, and all 39 files in `public/` were present in `dist/`.
- The local and custom-domain builds used the custom-domain `site` and `/`
  base; the GitHub Pages build retained the GitHub origin and `/ACBB-v2` base.
- Custom-domain output contained no generated `/ACBB-v2` URL prefix.
- `dist/` remains ignored by Git.
- The deployment workflow, site-path helper, assets, DNS, GitHub Pages
  settings, and deployment state were not changed.
