# mariusz.au

Personal homepage and articles, built with [Jekyll](https://jekyllrb.com) and published by GitHub Pages at <https://mariusz.au>.

## Writing an article

1. Create a branch.
2. Start the article in `_drafts/` (copy `_drafts/example-project-write-up.md`). Drafts are never published.
3. Preview locally: `bin/preview`, then open <http://localhost:4000>. It includes drafts and reloads on save (another port: `PORT=4100 bin/preview`).
   Needs only podman or docker — it runs the same Jekyll version GitHub Pages uses.
4. When it's ready, move it to `_posts/YYYY-MM-DD-slug.md`. It will be published at `/blog/slug/`.
5. Open a pull request. The **Pages** workflow builds the site as a check; merging to `main` deploys it.

Front matter for an article:

```yaml
---
title: "Article title"
description: One sentence for search results and link previews.
tags: [kubernetes, java]
---
```

Images go in `assets/img/` and are referenced as `/assets/img/name.png`.

### With Claude Code

The `blog-post` skill (`.claude/skills/blog-post/SKILL.md`) holds the conventions above plus the
voice, a privacy check for home-lab details and a final editing pass. In this repo, ask Claude Code
to "start a blog post about …" or "review my draft", or run `/blog-post`.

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
| `.github/workflows/pages.yml` | Build on every PR, deploy on `main` |
| `.claude/skills/blog-post/` | Claude Code skill for writing and publishing articles (not part of the site) |

Also generated: `/feed.xml` (RSS/Atom) and `/sitemap.xml`.
