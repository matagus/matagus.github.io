# matagus.github.io

Personal site built with [Hugo](https://gohugo.io/) and the [mksite](https://github.com/conanzhangtech/mksite) theme (portfolio, research, articles). Live at https://matagus.github.io/.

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

Push to `master`. The workflow in `.github/workflows/hugo.yml` builds with the latest Hugo and deploys to GitHub Pages automatically. Deploys show up in the Actions tab.

One-time setup (already done): repository Settings → Pages → Source: **GitHub Actions**.

## Maintain

- Add content: `hugo new projects/my-app`, `hugo new research/my-paper`, or `hugo new articles/my-post`; edit the new folder's `index.md`, set `draft = false`, commit, push.
- Homepage text: `content/_index.md`. Site settings: `hugo.toml`.
- Update Hugo locally: `brew upgrade hugo`. CI always uses the latest release.
- Update the theme: `git submodule update --remote themes/mksite`, then commit and push.

The old blog (posts, images, hugo-ink theme) is preserved in Git history.