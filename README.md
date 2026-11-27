# Silent Orb Website

Static corporate site built with [Tome](https://github.com/silentorb/tome) (`tome-static-site` + Astro). Output: `dist/`.

## Content

- **Pages:** `content/data/{shard}/{id}.md` — published at `/{id}/`. Author internal cross-links as `./{id}.md` (or `[[id]]`).
- **Legacy paths:** `content/model/redirects.json` maps former pretty URLs (e.g. `business/vision`) to node ids; the static build writes HTML redirect stubs at those paths.
- **Model:** `content/model/corpus.json` — `staticSite.homeNodeId` points at the site home node (also rendered as `/`).
- **Cache:** `data/tome.sqlite` (gitignored).

## Development

### silentorb-workbench (recommended)

Clone as a sibling of [silentorb-workbench](https://github.com/silentorb/silentorb-workbench):

```
parent/
  silentorb-workbench/
  silentorb-web/
```

From the workbench root:

```bash
bash scripts/build-silentorb-web.sh   # → ../silentorb-web/dist/ (alias of scripts/ci-local.sh silentorb-web)
bash scripts/serve-silentorb-web.sh   # http://127.0.0.1:8080/
```

VS Code tasks: **Silentorb Web: build** / **Silentorb Web: serve**.

From this repo (Docker required; uses the pinned image):

```bash
bun run web:build   # same as bash scripts/ci-build-static-site.sh
bun run web:serve
```

### Legacy reference

A full copy of the pre-migration Handlebars generator lives in `_legacy-src/` (gitignored). Recreate from git history if missing. Run `bun scripts/migrate-legacy-content.ts` to regenerate Tome content from that archive.

## CI / deploy

GitHub Actions (`.github/workflows/deploy-static-site.yml`) calls Tome's reusable deploy workflow: it runs `scripts/ci-build-static-site.sh` in the Tome release image pinned by `Dockerfile` (`FROM ghcr.io/silentorb/tome:<x.y>`), syncs `dist/` to S3, and invalidates CloudFront on pushes to `main` (and manual dispatch). Dependabot bumps the pin.

The local build is the same script. To build against local Tome / Imp working trees instead of the published image, run `scripts/ci-local.sh silentorb-web` from silentorb-workbench (it builds the Tome image first and passes it as `TOME_IMAGE`).

See [`docs/features/static-website-deploy.md`](docs/features/static-website-deploy.md) for AWS OIDC setup and troubleshooting.
