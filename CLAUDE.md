# CLAUDE.md

## Project Overview

Personal website for abhinavjohri.com, built with Astro + Tailwind CSS v4 + MDX.

## Setup & Development

```bash
npm install          # Install dependencies
npm run dev          # Dev server at localhost:4321
npm run build        # Build to dist/
npm run preview      # Preview production build
```

## Architecture

- **astro.config.mjs** — Site config, integrations (MDX, sitemap), Shiki highlighting, Tailwind via Vite plugin
- **src/content.config.ts** — Blog collection schema (glob loader, Zod validation)
- **src/content/blog/** — MDX blog posts with frontmatter (title, description, pubDate, tags, draft)
- **src/layouts/Layout.astro** — Base HTML layout with Google Fonts (Inter, JetBrains Mono)
- **src/components/** — Header, Footer, BlogPostCard, Mermaid (client-side), Video (iframe wrapper)
- **src/pages/** — File-based routing: index, blog/index, blog/[...slug]
- **src/styles/global.css** — Tailwind v4 CSS-based config with @theme directive, B&W palette
- **public/** — Static assets, CNAME for custom domain

## Key Patterns

- Tailwind v4: configured via CSS `@theme` in `src/styles/global.css`, not `tailwind.config.js`
- Mermaid diagrams: client-side rendered via `<Mermaid>` component in MDX
- Content collections: use `getCollection("blog")` and `render(post)` APIs
- Drafts: filtered in production via `import.meta.env.PROD` check

## Deployment

GitHub Actions deploys to GitHub Pages on push to `master`.
Custom domain: abhinavjohri.com (configured via `public/CNAME`).
Repo Settings > Pages > Source must be set to "GitHub Actions".
