# matagus.github.io

Personal site built with [Hugo](https://gohugo.io/) and the [mksite](https://github.com/conanzhangtech/mksite) theme. Live at https://matagus.dev/.

## Run locally

Install Hugo (0.146+) and Git, then:

```sh
brew install hugo   # macOS; other platforms: gohugo.io
git clone --recurse-submodules git@github.com:matagus/matagus.github.io.git
cd matagus.github.io
hugo server -D
```

Open http://localhost:1313. If `themes/mksite` is empty, run `git submodule update --init --recursive`.

## Publish online

Push to `main`. The workflow in `.github/workflows/hugo.yml` builds with the latest Hugo and deploys to GitHub Pages automatically. Deploys show up in the Actions tab.

One-time setup (already done): repository Settings → Pages → Source: **GitHub Actions**, custom domain `matagus.dev` (kept in `static/CNAME`).

Feeds: `/index.xml` covers everything, each section has its own; sitemap at `/sitemap.xml`.

## Maintain

- Homepage text: `content/_index.md`. Site settings: `hugo.toml`.
- Update Hugo locally: `brew upgrade hugo`. CI always uses the latest release.
- Update the theme: `git submodule update --remote themes/mksite`, then commit and push.

The old blog remains in Git history.

## Content types

- **Projects** — `hugo new projects/my-app`: cards with a cover picture, facts and links.
- **Research** — `hugo new research/my-paper`: drop in a `.pdf` for the built-in reader and citation box.
- **Articles** — `hugo new articles/my-post`: reading time and thumbnails.
- **Series** — add `series: ["Name"]` and `series_order: 1` to articles. Readers get "Part X of Y", prev/next links and a `/series/` page.
- **Quotes** — `hugo new quotes/author-name`: the quote goes in the body; set `author`, `source_url`, `source_title`.
- **Links** — `hugo new links/thing`: add up to 10 `links` (each with `title`, `url` and an optional `note`); the body is your commentary. Legacy entries with a single `link_url` still render.
- **Notes** — `hugo new notes/quick-update`: short, untitled updates.
- **Releases** — `hugo new releases/my-project-1-0`: set `project`, `version`, `release_url`; links to the matching Project entry when one exists.
- **Résumé** — a `content/resume/_index.md` page; prints to A4/PDF.
- **Docs/portfolio** — see the [theme guide](https://docs.open.czt.sh/mksite/).

Each command creates a folder with an `index.md` to edit. Set `draft = false` when ready, then commit and push. Tags on any post link to browsable `/tags/` pages.