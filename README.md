# minto-green.github.io

Personal engineering portfolio and technical build log built with [Astro](https://astro.build) and deployed to GitHub Pages.

## Local Preview

```bash
npm run dev
# Opens at http://localhost:4321
```

Build production output (also catches any frontmatter/Markdown errors):

```bash
npm run build
```

## Adding Content (Markdown-Only)

- **New project:** Add a `.md` file in `src/content/projects/` (set `category: "engineering"` or `category: "side-project"`).
- **New blog post:** Add a `.md` file in `src/content/blog/` (optionally set `projectSlug` to link it to a project page).
- **Images:** Put photos in `public/images/projects/` and reference them as `/images/projects/<filename>`.

## Deploying to GitHub Pages

1. Create a public repo named `minto-green.github.io` on GitHub and push this folder (`main` branch).
2. In GitHub repo **Settings → Pages**, set **Source** to **GitHub Actions**.
3. Every push to `main` builds and publishes automatically via `.github/workflows/deploy.yml`.
