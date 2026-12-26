# asik007.github.io

My personal site — portfolio, project write-ups, and blog. Built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Stack

- **Astro 7** — static output, content collections for blog/projects/CV
- **Tailwind CSS 4** via `@tailwindcss/vite`
- **RenderCV** — the CV on `/CV` is generated from YAML (`src/content/cv/cv.yml`)
- **GitHub Actions** — renders CV PDFs, builds, and deploys on every push to `master`

## Local development

Requires Node >= 22.12.

```bash
npm ci
npm run dev      # http://localhost:4321
npm run build    # production build -> dist/
npm run preview  # serve dist/ locally
```

## Adding content

- **Blog post / project:** drop a `.md`/`.mdx` file into `src/content/blog/` or `src/content/projects/` with `title`, `description`, and `pubDate` frontmatter. The filename becomes the URL slug.
- **CV:** edit `src/content/cv/cv.yml` (RenderCV format) — the page and PDF both update on deploy. Extra `*cv.yml` variants are rendered to `/cv-pdfs/<name>.pdf` but aren't linked from the site.

## Credit

Theme based off of the lovely [Bear Blog](https://github.com/HermanMartinus/bearblog/).
