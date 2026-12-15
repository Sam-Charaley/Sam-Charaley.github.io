# Sam-Charaley.github.io

Personal site. Plain Jekyll, no theme, built and hosted by GitHub Pages. RSS at `/feed.xml`.

Each project is **one Markdown file** in `_projects/`. GitHub turns it into a page, puts it on the Projects page under the right category, and updates the filter buttons. No coding needed to add one.

## Put it online (first time)

1. On GitHub, create a **public** repo named exactly `Sam-Charaley.github.io`.
2. Upload everything in this folder, keeping the folders (including `_projects`, `_layouts`, etc.).
3. Repo **Settings → Pages**: Source **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. After a minute or two, open https://sam-charaley.github.io

## Adding a project (the easy way)

1. If it has photos, upload them first to `assets/img/projects/` (on GitHub: open that folder → **Add file → Upload files**).
2. Go to **https://sam-charaley.github.io/new/** (a private helper page, not linked from the site).
3. Fill in the form and click **Create on GitHub**. GitHub opens with the file already written.
4. Click **Commit changes**. The site updates in about a minute.

## Adding a project (by hand)

Copy `PROJECT_TEMPLATE.md` into `_projects/`, rename it (e.g. `_projects/keyboard-build.md`), and fill it in. The file name becomes the web address: `/projects/keyboard-build/`.

Examples for each kind of project are in `_projects/example-music.md` and `_projects/example-making.md`. They're hidden (`published: false`) until you change them.

### What a project can include

| Field | What it does |
|---|---|
| `category` | `research`, `software`, `music`, `making`, or `other` |
| `featured: true` | Shows it on the home page |
| `image` | Cover photo on the card and page |
| `gallery` | A grid of photos with captions |
| `audio` | Audio players (upload the .mp3 to `assets/audio/`) |
| `youtube` | Embeds a video. Paste just the ID, the part after `v=` |
| `links` | Code, live app, print files, sheet music, anything |

To add a new category (say, "Competitions"), add it to `_data/categories.yml`.

## Writing posts

Create a file in `_posts/` named `YYYY-MM-DD-short-title.md`, starting with:

```
---
title: Design freeze for lesionfair
project: skin-lesion-fairness
---
```

The `project:` line (optional) links the post to that project, and it appears under "Updates" on the project page.

## Preview on your Mac (optional)

```
bundle install
bundle exec jekyll serve
```

Then open http://localhost:4000.

## Before you share the link

Search for `TODO` and fill in or delete every one. Yellow highlighted text on the site is a TODO.
