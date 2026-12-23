# Laravel Newsroom & CMS Kit

A public Antigravity plugin providing production-tested **rules** and **skills** for Laravel CMS, newsroom portals, Tabler admin panels, and high-volume MySQL databases.

## What's Included

- **Always-On Rules (`rules/AGENTS.md`)**: Guardrails for 1M-row MySQL safety, Tabler UI pitfalls, and Blade accessibility/performance.
- **Skills (`skills/`)**:
  - `laravel-million-row-mysql` — Partition-safe migrations, chunked backfills, sargable queries, `FULLTEXT` with `LIKE` fallback, and SQL-aggregated reports.
  - `tabler-cms-admin-ui` — Collapsible Tabler sidebars, full CRUD edit parity, universal drag-and-drop + Cropper.js modal (with CKEditor 5 exclusion), and modal `<pre>` contrast fixes.
  - `laravel-blade-ads-seo` — Slug-based `<x-ad>` components, in-article paragraph ad injection, lazy-loaded responsive images, ARIA tablist fixes, print CSS, and SEO/sitemaps.

## Installation (for Users)

### Via Antigravity CLI
```bash
agy plugin install https://github.com/<your-username>/laravel-newsroom-kit
```

### Per-Project (Team Shared via Git)
Clone or copy this repository into your project's `.agents/plugins/` directory:
```bash
git clone https://github.com/<your-username>/laravel-newsroom-kit .agents/plugins/laravel-newsroom-kit
```

### Global (All Your Projects)
```bash
git clone https://github.com/<your-username>/laravel-newsroom-kit ~/.gemini/config/plugins/laravel-newsroom-kit
```

## Publishing to GitHub (Maintainer Checklist)

1. Update `plugin.json` with your `author` and `repository` URL (replace `<your-username>` in this `README.md` as well).
2. Initialize Git and push to a public GitHub repository:
   ```bash
   cd laravel-newsroom-kit
   git init
   git add .
   git commit -m "feat: initial release of laravel-newsroom-kit plugin"
   git branch -M main
   git remote add origin https://github.com/<your-username>/laravel-newsroom-kit.git
   git push -u origin main
   ```
