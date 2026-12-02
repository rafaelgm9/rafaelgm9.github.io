# CLAUDE.md

Personal website (academic + SWE/AI/ML) built on the as-folio Astro theme. Astro 6, Tailwind CSS v4, TypeScript.

- Always use `yarn` (never npm/npx). `yarn dev`, `yarn build`, `yarn test`, `yarn lint`, `yarn check`.
- Single source of site configuration: `src/config/site.ts`.
- Content lives in `src/content/*` (collections defined in `src/content.config.ts`) and `src/data/*` (bib, yml).
- Commits follow Conventional Commits (commitlint + husky).
- Deploy: GitHub Pages via `.github/workflows/deploy.yml`; `ASTRO_SITE` / `ASTRO_BASE` env vars control URLs.
- Theme details and options: `CUSTOMIZE.md`.
