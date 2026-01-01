# matagus.github.io

Personal site built with [Hugo](https://gohugo.io/) and the default [Ananke](https://github.com/gohugo-ananke/ananke) theme. Live at https://matagus.github.io/.

## Run locally

Install Hugo and Git, then:

```sh
brew install hugo   # macOS; other platforms: gohugo.io
git clone --recurse-submodules git@github.com:matagus/matagus.github.io.git
cd matagus.github.io
hugo server -D
```

Open http://localhost:1313. If `themes/ananke` is empty, run `git submodule update --init --recursive`.

## Publish online

Push to `master`. The workflow in `.github/workflows/hugo.yml` builds with the latest Hugo and deploys to GitHub Pages automatically. Deploys show up in the Actions tab.

One-time setup (already done): repository Settings → Pages → Source: **GitHub Actions**.

## Maintain

- Add a post: `hugo new content posts/my-post.md`, write it, set `draft = false`, commit, push.
- Update Hugo locally: `brew upgrade hugo`. CI always uses the latest release.
- Update the theme: `git submodule update --remote themes/ananke`, then commit and push.
- Site settings live in `hugo.toml`. Keep it minimal.

The old blog (posts, images, hugo-ink theme) is preserved in Git history before this reset.