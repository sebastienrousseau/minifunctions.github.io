<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

<p align="center">
  <img src="https://cloudcdn.pro/mini-functions/v1/logos/mini-functions.svg" alt="Mini Functions logo" width="120" height="120" />
</p>

<h1 align="center">minifunctions.com</h1>

<p align="center">
  The source of <a href="https://minifunctions.com/">minifunctions.com</a>,
  the website of the Mini Functions Rust library, in English, German,
  Spanish and French.
</p>

---

## What this is

[Mini Functions](https://github.com/sebastienrousseau/mini-functions) is a
Rust library of utility and wrapper functions. Version 0.0.13 is its final
release: the library is deprecated and unmaintained. This repository
builds its website, which says so and maps each module to the crate to use
instead: a home page, a functions page, a QR code page and an about page
in four languages, served from Cloudflare Workers static assets.

The library's API reference is on [docs.rs](https://docs.rs/mini-functions);
this repository does not build it.

## Build

Requirements: [mise](https://mise.jdx.dev/) (it installs the `ssg`
release pinned in `mise.toml`, currently 0.0.77) and Python 3.11 or
newer.

```bash
git clone https://github.com/sebastienrousseau/minifunctions.github.io.git
cd minifunctions.github.io
mise install
make build    # build into public/ and run every check
make serve    # build, then serve on http://127.0.0.1:8000
```

`make build` fails on any of these:

- `scripts/contrast.py`: a colour token pair below WCAG AAA (7:1 text,
  3:1 UI) in light or dark mode;
- ssg's 10-pillar quality gate, an SRI hash that does not match its file,
  or a dangling `#fragment` (`scripts/post-build.py`,
  `scripts/anchor_headings.py`);
- `ssg audit` (WCAG, JSON-LD, hreflang, CSP/SRI, links, metadata, feeds,
  images);
- `scripts/check-seo.py`: a non-canonical internal link, sitemap entry,
  `og:url` or hreflang alternate, or a development host in the output.

## Layout

| Path | What it holds |
| :--- | :--- |
| `_posts/` | The pages: English at the top level, `de/`, `es/` and `fr/` for the translations |
| `_layouts/` | The `minifunctions` theme from [ssg-themes.github.io](https://github.com/sebastienrousseau/ssg-themes.github.io); change it there and run `make theme-sync THEME_DIR=<ssg-themes>/themes/toolkit` |
| `ssg.toml` | Site configuration, including the four locales |
| `scripts/` | Post-build fixes and checks, run by `make build` |
| `static/` | Files copied as they are: `BingSiteAuth.xml`, and `service-worker.js`, which retires the service worker of the previous site |
| `.well-known/security.txt` | RFC 9116 contact, also published at `/security.txt` |
| `wrangler.jsonc`, `worker/` | Cloudflare Workers static assets; `worker/notFound.js` answers `/404` with status 404 |
| `docs/WEBSITE-RUNBOOK.md` | The site's checklist against the website standard, with evidence |

Every image on the site is served from
[cloudcdn.pro](https://cloudcdn.pro/); the pages' CSP allows that host for
images and nothing else outside the site.

## Deploy

`.github/workflows/deploy-cloudflare.yml` builds the site and deploys
`public/`:

- pull request: a `wrangler deploy --dry-run` of both Workers;
- push to a `feat/**` branch: the `minifunctions-site-preview` Worker on
  workers.dev;
- push to `main`: the `minifunctions-site` Worker on the `minifunctions.com/*`
  route.

`.github/workflows/quality-gate.yml` runs `make build` on every pull
request and checks that `_layouts/` matches the theme at its pinned
commit.

## License

Dual-licensed under the [Apache License 2.0](LICENSE-APACHE) or the
[MIT licence](LICENSE-MIT), at your option. `LICENSES/` lists the
third-party code the layouts and scripts are adapted from.

Unless you explicitly state otherwise, any contribution intentionally
submitted for inclusion in the work by you, as defined in the Apache-2.0
license, shall be dual licensed as above, without any additional terms or
conditions.
