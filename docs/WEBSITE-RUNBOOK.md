<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Mini Functions Website Runbook

Domain: minifunctions.com · Repository: sebastienrousseau/minifunctions.github.io · Worker: minifunctions
Last verified: 2026-12-08

Part 2 of `WEBSITE-STANDARD.md`, filled in for this site. Output
directory: `public`. Security contact:
`https://github.com/sebastienrousseau/minifunctions.github.io/security/advisories/new`.
Policy:
<https://github.com/sebastienrousseau/minifunctions.github.io/security/policy>.
Retired paths: `/uuid/`, `/de/uuid/`, `/es/uuid/` and `/fr/uuid/` (mini-functions
0.0.13 has no UUID module) to the functions page of the same language, zone
rules. Documentation hosts: the library's API reference is rustdoc for the
`mini-functions` crate, built from sebastienrousseau/mini-functions, not
from this repository; docs.rs publishes it. docs.minifunctions.com should
301 to docs.rs and doc.minifunctions.com to docs.minifunctions.com, path and
query kept (zone rules, see the log).

## 1. Hosting and deploy
- [x] Workers named by product and type
  (2026-12-29: `minifunctions` is now `minifunctions-site` and `minifunctions-preview` is now
  `minifunctions-site-preview`; earlier entries use the old names.)
- [x] wrangler config: preview and env.production, route minifunctions.com/*
  (`wrangler.jsonc`: `minifunctions-preview` on workers.dev,
  `env.production` `minifunctions` with route `minifunctions.com/*`,
  zone_name `minifunctions.com`; 2026-12-08
  `npx wrangler@4.168.0 deploy --dry-run` passes for both environments).
- [x] not_found_handling 404-page; html_handling auto-trailing-slash
  (`wrangler.jsonc`; `worker/notFound.js` answers `/404` and `/404/`
  with status 404; 2026-12-08 on the preview `/no-such-page`, `/404`
  and `/404/` answer 404, `/functions` and `/functions/index.html` 307
  to `/functions/`).
- [x] Deploy workflow: preview on pull requests, production from main
  (`.github/workflows/deploy-cloudflare.yml`: dry run on pull requests,
  preview on `feat/**` pushes, production on `main`).
- [x] Deploy token created by the owner and stored as a secret
  (2026-12-08: the `feat/v0.0.3` push deployed `minifunctions-preview`
  with CLOUDFLARE_API_TOKEN and CLOUDFLARE_ACCOUNT_ID, run 48060885943
  success; values never read. `gh secret list` could not run: gh was
  unavailable; the finish script lists the secret names).
- [ ] GitHub Pages kept as fallback until one release has shipped.
  0.0.3 removes `pages.yml`, `release.yml` and `CNAME`, so main deploys
  only the Worker; the last Pages deployment stays as the fallback until
  the live domain is verified on the Worker, then the Pages site and
  `gh-pages` are deleted (`/tmp/minifunctions.github.io/finish-release.sh`).
  Pending.

## 2. Cloudflare zone
- [ ] DNSSEC on, DS at registrar, AD returned. 2026-12-08
  `dig +dnssec minifunctions.com @1.1.1.1`: no `ad` flag. Pending: owner
  zone script (step D).
- [x] Apex and www proxied; verification records DNS-only (2026-12-08:
  apex and www resolve to Cloudflare 104.21.41.66 and 172.67.189.196;
  the two `google-site-verification` TXT records are DNS-only by nature).
- [x] SPF -all, DMARC reject, null MX, empty DKIM (2026-12-08 `dig`:
  `v=spf1 -all`; `_dmarc` `p=reject; sp=reject`; MX `0 .`;
  `*._domainkey` `v=DKIM1; p=`).
- [x] CAA (2026-12-08 `dig CAA`: digicert.com, letsencrypt.org,
  pki.goog, ssl.com and comodoca.com, issue and issuewild).
- [ ] Full (strict), TLS >= 1.2, TLS 1.3, Always HTTPS, HTTPS rewrites.
  Always HTTPS is on (`http://minifunctions.com/` 301 to `https://`).
  The SSL mode is not readable without a token. Pending: owner zone
  script (step E, after Pages is retired).
- [ ] HSTS 12 months, includeSubDomains, preload; preload list submitted.
  The apex sends `max-age=31536000; includeSubDomains; preload`
  (2026-12-08 `curl -sI`); preload submission not verified. Pending:
  owner.
- [ ] Redirect 1: retired paths (`/uuid/` in four languages to
  `/functions/`), ordered first. Pending: owner zone script (step A).
- [ ] Redirect 2: www to apex, one hop, both schemes. 2026-12-08
  `http://www.minifunctions.com/about/?q=1` answers 301 to
  `https://www.minifunctions.com/about/?q=1`, then the apex: two hops.
  Pending: owner zone script (step A).
- [ ] Redirect 3: /index.html to directory. 2026-12-08
  `/about/index.html` answers 200 from GitHub Pages; the Worker answers
  307. Pending: owner zone script (step A).
- [ ] Redirect 4: trailing slash. 2026-12-08 `/about` answers 301 from
  GitHub Pages; the Worker answers 307. Pending: owner zone script
  (step A).
- [ ] Security headers rule, CSP covering every third-party host.
  Every page carries a CSP meta tag (images from cloudcdn.pro only) and
  the deployed `_headers` sets CSP, `X-Content-Type-Options`,
  `Referrer-Policy` and `Permissions-Policy` (seen on the preview); the
  zone rule is not verified. Pending: owner zone script.
- [ ] Cache rule for fingerprinted assets. Pending: owner zone script.
- [ ] WAF managed rules and the scanner/method block rule. Pending:
  owner zone script.
- [ ] Rate limit, log read after one week. Pending: owner zone script.
- [ ] Bot Fight Mode off, no AI-crawler block, Email Obfuscation off.
  Pending: owner zone script.
- [ ] security.txt: Contact (GitHub advisories), Policy, Expires
  2027-11-30. The site publishes it at both paths (preview: 200 for
  `/.well-known/security.txt` and `/security.txt`). On the live domain
  Cloudflare's managed security.txt shadows it with a personal mailbox
  (2026-12-08). Pending: owner zone script (step C).

## 3. Build
- [x] ssg at the latest release, pinned in mise (`mise.toml`
  `"cargo:ssg" = "0.0.77"`; releases/latest is v0.0.77; CI installs the
  0.0.77 musl archive checked against SHA-256 `4e2633b0...5a55452`, the
  digest published with the release, re-verified 2026-12-08).
- [x] Post-build script idempotent; drops unpublished outputs (2026-12-08:
  running `post-build.py` and `prune-output.py` a second time over a
  built tree leaves it byte-identical, `diff -rq` empty; the nested
  per-directory copies, ssg caches, `CNAME` and `/404/` are removed).
- [x] No development host in the output (`check-seo.py`: 0 problems).

## 4. Pages and SEO
- [x] Canonical, og:url, hreflang, sitemap and links use /x/
  (`check-seo.py`: 0 problems; hreflang alternates rewritten from
  `/x/index.html` to `/x/`).
- [x] Titles <= 60, descriptions 110 to 160, unique (titles 33 to 54,
  descriptions 132 to 147 characters, all different).
- [x] One h1 per page (the hero headline; content headings start at h2).
- [x] noindex on 404, thank-you and retired pages; not in the sitemap
  (`404.html` carries `noindex, follow`; the sitemap lists the 16
  content pages only; the retired `/uuid/` pages are not built).
- [x] JSON-LD valid (`ssg audit`: `[jsonld] OK`).
- [x] llms.txt (lists the 16 pages by canonical URL).
- [x] Every external link 200; forms post to real endpoints (2026-12-08
  every GitHub, docs.rs, apache.org, opensource.org,
  sebastienrousseau.com, static-site-generator.com and skeletonic.com
  link answered 200; the nine crates.io crates answered 200 from the
  crates.io API and from a browser user agent; the site has no form).
- [ ] Image alt, width and height; social cards. Every image has alt,
  width and height (`ssg audit` `[images] OK`). The social card is
  `https://cloudcdn.pro/mini-functions/v1/github/github-mini-functions.png`
  (3021 by 1597); a 1200 by 630 card
  (`mini-functions/v1/og/home.png`) is not on cloudcdn.pro. Pending:
  upload.

## 5. Search consoles
- [ ] Google Search Console verified; sitemap submitted; old ones removed.
  Two `google-site-verification` TXT records exist. Pending: owner.
- [ ] Bing Webmaster Tools verified; sitemap submitted. `BingSiteAuth.xml`
  is published. Pending: owner.
- [ ] Ahrefs Webmaster Tools verified; site audit run. Pending: owner.
- [ ] Fixed issues sent for validation after the release. Pending: owner.

## 6. Release
- [ ] feat/v0.0.3 pull request, preview checked, merged by the owner.
  Preview checked 2026-12-08 (16 sitemap pages 200, 404 page 404, 46
  deployed files byte-identical to `public/` except `sbom.cdx.json`,
  whose timestamp and serial differ per build). PR and merge pending:
  `/tmp/minifunctions.github.io/finish-release.sh`.

## 7. Verification (live domain, after deploy)
- [ ] Every check in WEBSITE-STANDARD.md section 7 passes. Pending:
  production deploy and the zone script.

## Log
- 2026-12-08: VuePress 1 site ported to ssg 0.0.77 with the
  `minifunctions` theme, four locales; `make build` passes (contrast
  297 pairs, quality gate 10/10, `ssg audit` all gates, `check-seo` 0).
  `npm audit` on the removed VuePress tree: 136 advisories (6 critical,
  37 high), gone with it.
- 2026-12-08: the copy now states that mini-functions 0.0.13 (crates.io,
  7 November 2026) is the final release, deprecated and unmaintained, as
  the library's README says, and maps its ten modules to their crates.
- 2026-12-08: `feat/v0.0.3` pushed; Deploy Cloudflare run 48060885943
  success; preview `minifunctions-preview.team-rousseau-account.workers.dev`
  serves all 16 pages 200 and `/no-such-page` 404.
- 2026-12-08: documentation hosts are backwards and broken.
  `docs.minifunctions.com/` and `doc.minifunctions.com/` both 301 to
  `https://doc.minifunctions.com/mini_functions/index.html`, which answers
  GitHub Pages' "Site not found" 404: no repository claims the host, so
  the record is a dangling GitHub Pages name. The docs are rustdoc for the
  mini-functions crate (another repository), on docs.rs. The zone script
  offers docs. to docs.rs and doc. to docs. (path and query kept), with
  proxied dummy records in place of the GitHub ones.
