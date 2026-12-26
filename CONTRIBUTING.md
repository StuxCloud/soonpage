<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://global.media.stux.cloud/logo-light.png"><source media="(prefers-color-scheme: light)" srcset="https://global.media.stux.cloud/logo-dark.png"><img src="https://global.media.stux.cloud/logo-dark.png" height="80" alt="Stux.Cloud Logo"></picture>
</p>

# Contributing to Coming Soon Page

This is a small static HTML template, owned by Stux.Group (see the
[License](README.md#license) section). This document is for anyone working on
the template itself (not a downstream deployment).

## Local setup

There's no build step or dependencies — just clone the repo and run
`./dev-server.sh [port] [--lan]` (or `dev-server.bat [port] [--lan]` on Windows), which starts
a local static server pointed at the directory. Then open
`http://127.0.0.1:8000`. With `--lan` it also listens on your local network and
prints the addresses to open on a phone or another device.

## Project conventions

- Static HTML pages (`index.html`, `legal.html` + `legal/`, `changelog.html`, `404.html`) — no framework, no build step, no backend.
- Keep it lightweight and dependency-free; fonts are self-hosted under `assets/fonts/` rather than pulled from a third-party CDN — if you add a font weight, update `assets/fonts/fonts.css` and re-check which pages actually reference it.
- `changelog.html` fetches and renders `CHANGELOG.md` at runtime — don't hand-duplicate changelog content into it.
- General contact uses `hello@stux.cloud`; legal-page contact uses `legal@stux.cloud`.
- This page is reused for a service, instance, project, or the website itself — keep copy generic enough to cover all of those.
- Match the existing code style: no comments explaining *what* the markup does, only *why* when something is genuinely non-obvious.
- The sitemap (`sitemap.xml`, `sitemap/index.html`, `robots.txt`) is generated: after adding or removing a page, edit the `PAGES` list in `scripts/build-sitemap.py` and run `python scripts/build-sitemap.py`, then commit the result

## Discord previews and icons

- Every page except `404.html` has a Discord link preview: a pre-built `<script id="discord:component-embed">` block in its `<head>`, written by `python scripts/build-discord-embeds.py` from the page's `<title>` and `<meta name="description">` (the coming-soon page's text and buttons are set at the top of the script; `build-sitemap.py` runs it too). Re-run it after changing a page's title or description or adding a page; `--check` only reports stale pages
- The icon set is `favicon.ico`, `apple-touch-icon.png`, `site.webmanifest` and `assets/img/icon-*.png`. Every page's `<head>` carries the same four tags for them (`favicon.ico`, `icon-512.png`, `apple-touch-icon.png`, `site.webmanifest`); copy them as-is into any new page
- `bash tests/site.sh` (Python 3.8+, no dependencies) checks every preview and the icon set; CI runs it with `tests/version.sh`

## Checking in Safari's engine (WebKit)

Safari's engine, WebKit, can be checked on Windows through WSL: its Ubuntu (`wsl -d Ubuntu`) has PHP and
GNOME Web (`epiphany`), a Safari-like browser on the same engine. In Ubuntu, from this repo under `/mnt/<drive>/...`:

```bash
./dev-server.sh 8001 &        # another port than the Windows copy, so both can run
epiphany http://127.0.0.1:8001/
```

Ubuntu's PHP is newer than the 7.4 the Stux projects use, so the server warns about it; that's fine for
checking the pages. The window opens on the Windows desktop. It draws in software, so it is slower than a real browser. Close it
when you're done and stop the server (`kill %1`). It doesn't replace a real iPhone or Mac: check those for
touch and for anything that looks off.

## Branches and going live

- **`main` is what's live.** Nothing is pushed to it directly: it only changes when a pull request from `staging` is merged. Merging into `main` deploys the site to GitHub Pages.
- **`staging` is the last check before live.** It only changes when a pull request from `test` is merged. There's no staging deployment, so this is where CI and a final review happen.
- **Work happens on `test`**, or on a feature branch off `test` that's merged back into it. Releases are made on `test` too; `commit.sh` / `commit.bat` refuse to run on `staging` or `main`.
- **Going live:** push `test` with its tag (`git push origin test --tags`), open a pull request into staging (`gh pr create --base staging --head test`), then once it's merged open one from staging into main (`gh pr create --base main --head staging`). Each needs CI to pass and is reviewed and merged by Leo.

## Versioning

This project uses [Date Versioning](https://datevers.ing). To release:

1. Add a `## vYY.MM.DD` entry at the top of `CHANGELOG.md`, with its sections in this order: Added, Changed, Fixed, Removed, Security, Deprecated.
2. Set `VERSION.md` to the same bare version (no `v`): today's **UTC** date as `YY.MM.DD`, or `YY.MM.DD-1`, `-2`… for later releases the same UTC day. Never a future date. Use UTC, not local time: just after midnight in the UK it is still the previous day in UTC.
3. Run `bash tests/version.sh`, `bash tests/site.sh` and `bash tests/sitemap.sh` (the last needs PHP and curl too).
4. Run `./commit.sh` (or `commit.bat` on Windows). It checks the version, commits and tags `vYY.MM.DD`, and never pushes.
5. Push `test` with its tag (`git push origin test --tags`) and open a pull request into `staging` (`gh pr create --base staging --head test`). Once it is merged, open one from `staging` into `main` (`gh pr create --base main --head staging`).

## Before committing

- Open `index.html` in a browser and check it renders correctly
- Check the page at common viewport widths (mobile/tablet/desktop) since it's meant to be responsive

---

*Stux.Cloud is a part of the [Stux.Group](https://github.com/StuxGroup) brand of businesses.*
