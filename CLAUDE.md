# CLAUDE.md

Personal site and articles at <https://mariusz.au>: Jekyll, built and deployed to GitHub Pages
by `.github/workflows/pages.yml`. Layout and the article workflow are in `README.md`.

## This repository is public

Everything pushed is public immediately and cannot be fully taken back — files, branch names,
commit messages, PR titles, descriptions and comments. GitHub keeps PR refs after a branch is
deleted, and public event archives keep PR text permanently.

- Never put internal infrastructure details here: hostnames, domains other than mariusz.au,
  IP or MAC addresses, private repository names, local paths, cluster or service names, exact
  versions of self-hosted software, configuration, ports, home-automation entity names,
  credentials, or anything about the household. Use placeholders (`192.0.2.10`,
  `ha.example.com`).
- Drafts stay local until they have been reviewed. Do not push a branch that contains a draft
  that has not passed the review; pushing a branch publishes its whole history.
- If a private `blog-post` skill is available, use it for any article work.

## Working rules

- `main` is protected: changes only through a pull request, and the `build` check (Jekyll
  build plus link/image check) must pass on an up-to-date branch. No force-push.
- Do not merge pull requests; the owner merges.
- Keep `github-pages` in the `Gemfile` in step with <https://pages.github.com/versions.json>.
- Only GitHub-owned actions and `ruby/setup-ruby` are allowed to run. A new action must be
  allow-listed in the repository's Actions settings first, or the build fails.
- Do not commit build output (`_site/`) or `Gemfile.lock`.

## Commands

- `bin/preview` — local preview with drafts and live reload at `http://localhost:${PORT:-4000}`.
- `bin/check` — build including drafts and run the same link/image check as CI.
- Both need only podman or docker.
