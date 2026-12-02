# rafaelgm9.github.io

Personal website of Rafael Garcia Mar — a mix of academic portfolio (publications, CV) and software engineering / AI / ML work (projects, blog).

Built with [Astro](https://astro.build), Tailwind CSS v4 and TypeScript, starting from the [as-folio](https://github.com/dadangnh/as-folio) theme by Dadang NH (MIT).

## Development

Requires Node 24+ and Yarn 4 (via Corepack).

```bash
corepack enable
yarn install
cp .env.example .env   # set ASTRO_SITE / ASTRO_BASE
yarn dev               # http://localhost:4321
yarn build             # production build + Pagefind search index
```

## Where to edit

| What                      | Where                                      |
| ------------------------- | ------------------------------------------ |
| Name, bio line, socials, nav, features | `src/config/site.ts`          |
| About-page bio            | `src/data/about.mdx`                       |
| Publications              | `src/data/papers.bib`                      |
| CV                        | `src/data/cv.yml` (+ PDF in `public/assets/pdf/`) |
| Blog posts                | `src/content/posts/`                       |
| Projects                  | `src/content/projects/`                    |
| News on the home page     | `src/content/announcements/`               |

See [CUSTOMIZE.md](CUSTOMIZE.md) for the full theme guide.

## Deployment

GitHub Actions builds and deploys to GitHub Pages on every push to `main` (`.github/workflows/deploy.yml`). In **Settings → Pages**, set the source to **GitHub Actions**. Optionally override `ASTRO_SITE` / `ASTRO_BASE` as repository variables.

> The repository is named `rafaelgm9.github.io`, so GitHub Pages serves it at the root of `https://rafaelgm9.github.io` (no `ASTRO_BASE` needed).

## TODO before going live

- [ ] Replace placeholder name details, email, affiliation and bio (`site.ts`, `about.mdx`)
- [ ] Add a profile photo (`public/assets/img/`) and update `site.author.avatar`
- [ ] Replace placeholder publications, projects, CV and blog post
- [ ] Add social handles (LinkedIn, Google Scholar, ORCID, …) in `site.ts`
- [ ] Add a CV PDF and set `site.cv.pdfPath` / `site.socials.cv_pdf`

## License

MIT — see [LICENSE](LICENSE). Theme © Dadang NH, MIT.
