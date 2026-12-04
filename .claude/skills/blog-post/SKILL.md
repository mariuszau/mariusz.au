---
name: blog-post
description: Write, edit, review or publish an article for mariusz.au. Use when asked to start a blog post, draft or rewrite an article, turn a project (home automation, Kubernetes home lab, side projects) into a write-up, review a draft before publishing, or publish a draft. Covers file layout, front matter, voice, a privacy check for home-lab details, a final editing pass and the branch → preview → PR workflow.
---

# Writing an article for mariusz.au

The site is Jekyll on GitHub Pages. Articles are Markdown. Nothing is public until it is in
`_posts/` **and** merged to `main`.

## 1. Start

1. Work on a branch: `git switch -c post/<slug>` (never commit to `main`).
2. Agree the angle with the author before writing much: who is the reader, what problem, what
   is the one thing they should take away. One article = one idea; split if there are two.
3. Create `_drafts/<slug>.md`. The slug is short, lowercase, hyphenated, and becomes the URL
   `/blog/<slug>/`.

Front matter (all three fields, always):

```yaml
---
title: "Plain, specific title — what it is, not a teaser"
description: One sentence, ≤ 160 characters, used in search results and LinkedIn/Slack previews.
tags: [home-assistant, kubernetes]
---
```

Tags: lowercase, hyphenated, reuse existing ones (`grep -h '^tags:' _posts/*.md`).

## 2. Gather facts from the real setup

Build the article from what actually runs, not from generic examples:

- Home Assistant: use the `home-assistant` MCP tools (automations, entities, history).
- Cluster: the `emu-k8s` repo (`~/IdeaProjects/home/emu-k8s`) and its module READMEs.
- Code: the project's own repo and git history (`git log` gives the real timeline and dead ends).

Quote config and code only after trimming it to the part that matters. Every claim about how
something behaves must come from config, logs or the author — never guess. If a fact is
unknown, ask the author or leave a visible `TODO:` in the draft.

## 3. Structure

- **Opening (2–4 sentences):** the problem and the result. The reader should know in the first
  paragraph whether the article is for them.
- **Why:** the context — what was annoying, broken or missing.
- **How it works:** a diagram or list of the parts first, then details. Code blocks always have
  a language (` ```yaml `, ` ```kotlin `, ` ```bash `).
- **What went wrong / what I learned:** the dead ends and surprises. This is usually the most
  useful part for readers; keep it.
- **Wrap-up:** where it stands now, what is next, link to the repo if public.

Headings are `##` and `###` (the layout renders the title as `#`). Images go in
`assets/img/<slug>/` and are referenced as `/assets/img/<slug>/name.png`, with alt text that
describes the image. Keep images under ~300 KB.

## 4. Voice

Defaults — the author may override them per article:

- First person, past tense for what was done ("I moved the recorder to MySQL"), present tense
  for how it works now.
- Australian/British spelling (colour, organise, behaviour).
- Short paragraphs (≤ 4 sentences), concrete numbers over adjectives ("cut 48 GiB", not "saved a
  lot of space").
- Explain an acronym the first time it is used, unless every reader knows it (HTTP, DNS).
- Be honest about trade-offs and mistakes; no selling.

## 5. Privacy check — mandatory before publishing

The articles describe a real home. Before moving a draft to `_posts/`, search it (text, code
blocks, images and screenshots) and remove or generalise:

- IP addresses (public **and** private, e.g. `192.168.x.x`, `10.x.x.x`), MAC addresses, serial
  numbers, device access codes.
- Hostnames and domains of the home lab (anything `*.cranberrysoft.com`, router or NAS names),
  internal URLs, ports exposed to the internet.
- Tokens, keys, passwords, webhook URLs, sealed-secret blobs, `kubeconfig` fragments.
- Things that reveal the household's routine or security: when the house is empty, alarm
  schedules, door/lock/camera entity names, presence automations, room-by-room camera views,
  location (street, suburb, GPS coordinates in config or photo EXIF).
- Names of family members or other people.

Replace with neutral placeholders (`192.0.2.10`, `ha.example.com`, `<token>`), and strip EXIF
from photos (`exiftool -all= file.jpg`). Tell the author what was changed. If unsure whether
something is sensitive, ask.

## 6. Final editing pass

Read the whole draft once more and remove:

- Filler openings and closings ("In today's fast-paced world…", "In conclusion…", "I hope this
  helps!").
- Inflated words: delve, leverage, seamless, robust, game-changer, unlock, elevate, journey,
  landscape, cutting-edge, "it's worth noting".
- Hedging and padding ("basically", "in order to", "it is important to note that").
- Uniform rhythm: three-item lists everywhere, every paragraph the same length, a bold
  lead-in on every bullet.
- Anything the author would not say out loud.

Then check: title matches the content; `description` is one sentence; every code block has a
language and runs/parses as shown; links work; images have alt text.

## 7. Preview

Ask the author to run `PORT=4100 bin/preview` and open <http://localhost:4100> (port 4000 is
taken on their Mac). Drafts show up dated today; it reloads on save. Do not start the preview
yourself unless asked — it runs in the foreground in a container.

## 8. Publish (only when the author says so)

```bash
git mv _drafts/<slug>.md _posts/$(date +%F)-<slug>.md
git add assets/img/<slug> 2>/dev/null || true
git commit -m "Post: <title>"
git push -u origin post/<slug>
gh pr create --fill
```

The **Pages** check builds the site on the PR. The author merges; about a minute later the
article is live at `https://mariusz.au/blog/<slug>/`. Do not merge the PR yourself.
