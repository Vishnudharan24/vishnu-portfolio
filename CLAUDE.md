# CLAUDE.md

Personal portfolio and blog, built with Astro 5 and deployed on Vercel.

## Commands

```bash
npm install
npm run dev      # local dev server
npm run build    # run before pushing; Vercel deploys from main
```

There are no tests or linter.

## Deployment

- Vercel is the only deployment target. A push to `main` deploys to production.
- GitHub Pages is not used. Ignore its failing Actions checks.
- Live site: https://vishnu-portfolio-mu-seven.vercel.app

## Layout

- `src/pages/index.astro`: the homepage. All content, markup and page scripts are inline here.
- `src/pages/blog/`: blog index and post pages.
- `src/content/blog/*.md`: blog posts. Schema is in `src/content.config.ts`. Only `status: published` shows on the homepage.
- `public/`: files served as is (`styles.css`, `assets/`).
- `public/admin/` and `public/config.yml`: Decap CMS config. `public/config.yml` and `public/admin/config.yml` are copies; change both.
- `astro.config.mjs`: `output: 'server'` with the Vercel adapter and CMS OAuth. Env vars are listed in `.env.example`.

## Legacy files: do not edit

The root `index.html`, `styles.css`, `assets/` and `blog/` are the old static site. Astro does not build them, so changes there never reach the live site. Edit the files under `src/` and `public/` instead.
