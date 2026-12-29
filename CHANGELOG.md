<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to minifunctions.com are documented here.

## [0.0.3] - Unreleased

### Changed

- The Cloudflare Workers say what they are: `minifunctions` is now `minifunctions-site` and
  `minifunctions-preview` is now `minifunctions-site-preview`. The route and the site are
  unchanged.
- The layouts come from the renamed, brand-free `toolkit` theme
  (formerly `minifunctions`) in ssg-themes.github.io. The product copy
  the old layouts printed now lives in each page's front matter, so
  the pages render as before.
- The site is built with ssg 0.0.77 instead of VuePress 1. ssg is
  pinned in `mise.toml` and installed in CI from its release archive,
  checked against the published SHA-256. The Node.js toolchain
  (`package.json`, `pnpm-workspace.yaml`, `deploy.sh`, ESLint and
  Prettier configuration) is removed, and with it the 136 advisories
  `npm audit` reported against its dependency tree (6 critical, 37 high).
- The layouts are a declared ssg theme, `minifunctions`, kept in
  ssg-themes.github.io; `make theme-sync` copies it and CI fails when
  `_layouts/` differs from the pinned commit.
- The pages say what the library is today: mini-functions 0.0.13 is the
  final release, deprecated and unmaintained, and `cjwt::JWT::validate`
  must not be used. The functions page maps each of the ten modules to
  the crate it re-exports and the crate to use instead. The copy
  describing version 0.0.4 (a date-function table, a `qrcode` 0.8
  example) is replaced by the 0.0.13 API.
- Home, functions, QR code and about pages keep their URLs in English,
  German, Spanish and French, with hreflang alternates and one
  `sitemap.xml`. The four `/uuid/` pages are retired: 0.0.13 has no UUID
  module. The zone redirects them to the functions page of the same
  language.
- minifunctions.com is served from Cloudflare Workers static assets
  (WEBSITE-STANDARD section 1): `wrangler.jsonc` deploys `public/` as
  `minifunctions-preview` on workers.dev from `feat/**` pushes and as
  `minifunctions` on the `minifunctions.com/*` route from `main`
  (`deploy-cloudflare.yml`, a dry run on pull requests). A missing path
  answers with the site's 404 page and status 404, `/404` included
  (`worker/notFound.js`).
- GitHub Pages no longer deploys: `pages.yml` and `release.yml` (which
  pushed the build to `gh-pages`) and the `CNAME` file are removed. The
  last Pages deployment stays as the fallback until minifunctions.com is
  verified on the Worker; the Pages site and the `gh-pages` branch are
  then deleted.
- Every image (logo, favicon, Open Graph card) comes from cloudcdn.pro;
  the pages' CSP allows that host for images.
- `/service-worker.js` now retires the VuePress PWA worker: a returning
  visitor's browser deletes the old caches and unregisters it, instead
  of showing the cached old site.
- `security.txt` (RFC 9116) is published at `/.well-known/security.txt`
  and `/security.txt`; `robots.txt` allows all and names the sitemap.
- Pinned GitHub Actions are kept current by Dependabot, with a 7-day
  cooldown.

### Added

- `docs/WEBSITE-RUNBOOK.md`, the site's checklist against the website
  standard.
