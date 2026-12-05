# mariusz.au

Personal homepage and articles, built with [Jekyll](https://jekyllrb.com) and published by GitHub Pages at <https://mariusz.au>.

## Writing an article

1. Create a branch.
2. Start the article in `_drafts/` (copy `_drafts/example-project-write-up.md`). Drafts are never published.
3. Preview locally: `bin/preview`, then open <http://localhost:4000>. It includes drafts and reloads on save (another port: `PORT=4100 bin/preview`).
   Needs only podman or docker — it runs the same Jekyll version GitHub Pages uses.
4. When it's ready, move it to `_posts/YYYY-MM-DD-slug.md`. It will be published at `/blog/slug/`.
5. Optional: `bin/check` builds the site (drafts included) and checks it for broken internal links,
   missing images and missing alt text — the same check the PR build runs. External links are not checked.
6. Open a pull request. The **Pages** workflow builds and checks the site; merging to `main` deploys it.

Front matter for an article:

```yaml
---
title: "Article title"
description: One sentence for search results and link previews.
tags: [kubernetes, java]
---
```

Images go in `assets/img/` and are referenced as `/assets/img/name.png`.

## Layout

| Path | What |
|---|---|
| `index.html` | Homepage; lists the five newest articles |
| `blog/index.html` | All articles |
| `_posts/` | Published articles (Markdown) |
| `_drafts/` | Unpublished articles |
| `_layouts/`, `_includes/` | Page templates |
| `assets/css/site.css` | All styling (light and dark) |
| `_config.yml` | Site settings and plugins (feed, SEO tags, sitemap) |
| `bin/preview` | Local preview in a container |
| `bin/check`, `bin/proof` | Link and image check (HTMLProofer), locally and in CI |
| `.github/workflows/pages.yml` | Build on every PR, deploy on `main` |

Also generated: `/feed.xml` (RSS/Atom) and `/sitemap.xml`.
