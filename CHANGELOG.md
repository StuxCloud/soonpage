# Changelog

All notable changes to Coming Soon Page are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Date Versioning](https://datevers.ing) since v26.10.23 (`YY.MM.DD`, the UTC release date, with `-1`, `-2`… for later releases the same day); earlier releases used [Semantic Versioning](https://semver.org/).

## v26.12.25-1

### Added

- **`tests/sitemap.sh`**, which CI runs. It checks that `sitemap.xml` and the `/sitemap/` page list exactly the pages in `scripts/build-sitemap.py`, that every page's footer links "Boring Legal Stuff" and "Sitemap", that `robots.txt` allows all crawlers and names the sitemap, and that no live page says noindex. It also checks the local dev server keeps itself out of search results

### Fixed

- **"Boring Legal Stuff" and "Sitemap" in every footer.** Only the home page linked them; the changelog, the legal pages and the sitemap page now do too
- **The local dev server stays out of search results.** Every response now says `noindex, nofollow` (an `X-Robots-Tag` header and a robots meta tag in each page), and its `/robots.txt` allows crawling without naming the sitemap. The live site is unchanged. It also redirects `/sitemap` to `/sitemap/`, as GitHub Pages does

## v26.12.25

### Added

- **Checking in Safari's engine (WebKit)** in `CONTRIBUTING.md`: how to open the dev server in GNOME Web, a Safari-like browser on the same engine, under WSL on Windows

### Fixed

- **`dev-server.sh` under WSL.** It took the Windows `php74` from the Windows PATH, which can't serve a Linux folder, so every page failed. Under WSL it now skips Windows programs and uses Ubuntu's own PHP
- **Shell scripts keep LF line endings** in every checkout (a new `.gitattributes`), so `dev-server.sh` and `commit.sh` also run under WSL or Linux from a Windows checkout. A Windows checkout could turn them to CRLF, and bash then refuses to start them

## v26.11.15-1

### Added

- **A `staging` branch.** Changes now go `test` → `staging` → `main`, each through a pull request. `commit.sh` and `commit.bat` refuse to run on `staging` as well as `main`, and after tagging they print the push and both `gh pr create` commands. CI also runs on pushes to `staging`. `CONTRIBUTING.md` has a new "Branches and going live" section, and the README's Versioning section describes the flow

## v26.11.15

### Added

- **`--lan`** for `dev-server.sh` and `dev-server.bat`: the local server listens on every interface (`0.0.0.0`) instead of only `127.0.0.1`, so a phone or another device on the same network can open it, and it prints the address to open for each of this machine's IPv4 addresses (usually the `192.168.x.x` one). Without `--lan` it stays on `127.0.0.1` only. The README and `CONTRIBUTING.md` describe it

## v26.11.13-1

### Changed

- The registered office on the Imprint now ends in "England, United Kingdom": **124 City Road, London, EC1V 2NX, England, United Kingdom**

## v26.11.13

### Changed

- Stux Group Ltd's registered office is now **124 City Road, London, EC1V 2NX, England** on the Imprint page (`legal/imprint.html`), replacing the old Mildenhall address. The company number (13160574) and "registered in England and Wales" are unchanged

## v26.11.07

### Added

- `LICENSE`, stating the repository is not licensed for reuse or redistribution

### Changed

- The licence is now **All rights reserved**: the README's License section no longer says the project is open source and available for use and modification, and neither does `CONTRIBUTING.md`

## v26.11.06-1

### Fixed

- CI passes again: the HTML check allows the colon in the Discord link preview's `id="discord:component-embed"` (html-validate's `valid-id` rule in relaxed mode, as the other Stux.Cloud pages have it). It had failed on every push since the previews were added

## v26.11.06

### Added

- A `test` branch. Work happens there, and changes reach `main` only through a pull request from `test` that needs CI to pass and is reviewed and merged by Leo. Release commits and tags are made on `test`

### Changed

- The README's **Local preview** section moved up from below the footer, and the README gains a **Contributing** section where it had none
- The README footer's Stux.Cloud and Stuxedo icons follow GitHub's light or dark theme (`icon-light`/`icon-dark` from each brand's media CDN) instead of using their GitHub avatars
- `CONTRIBUTING.md` calls this a small static HTML template rather than a single-file one (it has several pages), and ends with the Stux.Group note
- The changelog's intro uses the page's name, Coming Soon Page (it said Soonpage)
- CI runs on pushes to `test` as well as `main`
- The README's Versioning section and a new **Branches** section in `CONTRIBUTING.md` describe the `test` branch, and `commit.sh`/`commit.bat` suggest pushing to `test`

### Removed

- Python's `__pycache__` files, which had been committed by mistake. `.gitignore` now keeps them out

## v26.10.26

### Security

- CI uses Node.js 24 instead of the end-of-life Node.js 20, which has no fix for the Brotli decoder vulnerability CVE-2026-111497

## v26.10.23-1

### Added

- A full icon set from the brand's own icon: `favicon.ico` (16, 32 and 48px) and `apple-touch-icon.png` at the site root, and a `site.webmanifest` with 192px, 512px and maskable icons, so the page has a proper icon in browser tabs, bookmarks and on phone home screens (the home-screen icons sit on a white background, as iOS would otherwise fill the icon's transparent corners with black). Every page lists the same icons, served from this site instead of the media host
- Discord link previews: sharing any page in Discord shows a custom preview in the Stux.Cloud brand colour, with the page's name, what it is and a few links (Stux.Cloud on the coming-soon page; the legal pages link back to Boring Legal Stuff). Names and descriptions show as plain text, and the 404 page has none. They're pre-built into each page by `python scripts/build-discord-embeds.py`, which `scripts/build-sitemap.py` now runs too
- `tests/site.sh`, which checks that every preview is valid JSON under Discord's 3,000-byte limit and none is on the 404 page, that the icon files have the right sizes, and that every page's `<head>` carries the same icon tags. CI runs it

## v26.10.23

### Added

- `tests/version.sh`, which checks that `VERSION.md` is a valid Date Version, a real calendar date not in the future, and the same as the newest entry in this changelog

### Changed

- Switched from Semantic Versioning to [Date Versioning](https://datevers.ing): releases are numbered by their UTC release date as `YY.MM.DD`, with `-1`, `-2`… for later releases the same day. This release follows v3.0.6
- `commit.sh` and `commit.bat` refuse a `VERSION.md` that isn't a valid Date Version or is dated in the future (UTC), and warn when it's dated before today
- `README.md` and `CONTRIBUTING.md` describe Date Versioning and the release steps

## v3.0.6

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v3.0.5

### Changed

- The favicon follows the browser's light or dark theme: the deep icon (`icon-dark.png`) on light and the bright one (`icon-light.png`) on dark, straight from the brand's media host, so a brand colour change is just a new file there
- The logos and icons in the Markdown docs (README and the like) follow GitHub's light or dark theme, using each brand's `logo-light`/`logo-dark` and `icon-light`/`icon-dark` files

## v3.0.4

### Fixed

- The footer's copyright line had a second, hidden copy of the © icon inside its screen-reader text; it's gone, leaving the visible icon and a plain "©" for screen readers. Nothing changes on screen

## v3.0.3

### Changed

- The footer no longer says "Stux.Cloud is operated by Stux Group Ltd."; that belongs on the Imprint, which still says it. The copyright line names Stux.Cloud ("© 2026 Stux.Cloud. All rights reserved.") instead of Stux.Group

## v3.0.2

### Fixed

- The light/dark choice was saved in the browser under `stuxedo-theme`, a name left over from the Stuxedo page this one was built from; it's now `stuxcloud-theme` on every page, and the Cookies Policy names it correctly. A theme picked before this update resets to the system setting once

## v3.0.1

### Changed

- README footer now matches the Stux.Cloud `.github` footer ("Built & Maintained by Stux.Cloud…" and "Stux.Cloud is a part of the Stux.Group brand of businesses"), like every other Stux.Cloud repository

### Fixed

- The imprint said this page is published as Stux.Cloud, "which is operated by Stux.Cloud, which is operated by" Stux Group Ltd, repeating itself; it now reads "published as Stux.Cloud, which is operated by" Stux Group Ltd

## v3.0.0

### Changed

- Rebranded from Stux.Cloud's two-tone green to the single teal `#07878e`, which reads at about 4.1:1 on both the dark and light themes. Every green accent, gradient stop, floating-particle shade and site-banner accent is now `#07878e`; the dark and light backgrounds and text shift from green-tinted to teal-tinted (`#031d1e`, `#e6feff`, `#eef2f2`); button hover is a slightly brighter `#0a9ea6`
- The logo, icon and favicon pick up the new teal Stux.Cloud assets automatically from `global.media.stux.cloud`
- README links the archived earlier designs: [soonpage-v2](https://github.com/StuxCloud/soonpage-v2) (the two-tone green design)

## v1.1.2

### Changed

- The footer's copyright year is worked out automatically: the start year alone in the first year, then START–CURRENT

## v1.1.1

### Changed

- The copyright line reads Stux.Group instead of Stux Group Ltd

### Fixed

- The footer's Created-with icons are optically sized, so the heart no longer looks bigger than the code and coffee icons

## v1.1.0

### Added

- A dev-mode banner, the shared Stux site banner, shown on every page while `dev-server.sh`/`.bat` runs; `?banner=soon,maintenance,site` previews the other banner types locally, and production never shows one (`assets/site-banner.css`, `assets/site-banner.js`, `assets/site-banners.js`, `assets/dev-mode.js`)
- A "Created with love / code / coffee by Stux.Cloud" line in the footer of every page
- `/sitemap` (an HTML page in the site's layout listing every page) and `sitemap.xml`, committed as static files and regenerated with `python scripts/build-sitemap.py` (`lastmod` comes from each page's last git commit); `robots.txt` points at it and the footer links to it

### Changed

- `dev-server.sh`/`.bat` serve the site the way GitHub Pages does (`/changelog` for `changelog.html`, the 404 page for missing paths) through `.github/dev-router.php`, turn DEV_MODE on by default (`--no-dev-mode` to preview production), and run on PHP 7.4 like the other Stux projects (`PHP_BIN`, `php74`, or `%LOCALAPPDATA%\Programs\PHP\7.4`, with a warning otherwise)
- The copyright symbol in the footers is an icon, with a visually hidden "©" so screen readers still read it

## v1.0.4

### Changed
- `changelog.html` now sorts each release's `###` sections into a fixed order — Added, Changed, Fixed, Removed, Security, Deprecated — at render time, rather than trusting the order `CHANGELOG.md` lists them in; unknown section types go last
- Changelog type badges now use the fixed family palette — Added `#2ecc71`, Changed `#3ba7ff`, Fixed `#ffa64d`, Removed `#ff4d4d`, Security `#b06bff`, Deprecated `#8a8a94` — as tinted badges (coloured text on a light tint of the same hue), with darker variants of each for the light theme

## v1.0.3

### Fixed
- The footer's changelog/version link (and other footer links) turned accent-purple once visited — `a:visited` carries a pseudo-class, giving it higher CSS specificity than the plain `footer a` selector meant to keep footer links muted, so it kept winning regardless of source order. Every affected footer link now also styles `footer a:visited` explicitly.

## v1.0.2

### Fixed
- The headline read "This service/instance/project/website is" — an overly long, non-standard variant that also got visually cut off on smaller viewports. Changed to "This service and/or website is", matching the convention already used on StuxAPIs' and Stux.Dev's soonpage/maintenancepage.

## v1.0.1

### Fixed
- GitHub Pages was using the legacy branch-deploy build system, which can silently stop auto-deploying with no error recorded anywhere (discovered on SeasonalOverlaysLibrary — its live site served stale content for over an hour with no visible failure). Switched to GitHub Actions-based Pages deployment (`.github/workflows/pages.yml`), making every deploy an ordinary, observable CI run instead.

## v1.0.0

### Added

- Initial release: self-hosted Exo 2, Barlow and Inter fonts, a "Boring Legal
  Stuff" legal hub (`legal.html` + `legal/`), `changelog.html` that fetches and
  renders `CHANGELOG.md` at runtime, a version indicator fetched live from
  `VERSION.md`, cross-origin `postMessage` title sync, `dev-server.sh` /
  `dev-server.bat`, and a custom `404.html` error page
