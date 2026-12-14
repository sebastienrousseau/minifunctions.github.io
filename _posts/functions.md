---
name: "Mini Functions"
short_name: "Mini Functions"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "en-GB"
translation_key: "functions"
schema: "page"
changefreq: "monthly"
title: "Functions and their replacements | Mini Functions"
description: "The ten modules of mini-functions 0.0.13, the crate each one re-exports, and the crate to depend on now that the library is deprecated."
keywords: "mini-functions modules, Rust crates, cmn, dtt, hsh, qrc, rlg, vrd, jsonwebtoken, md-5, migration"
eyebrow: "Functions"
headline: "Ten modules and what replaces them"
lead: "Every module of mini-functions re-exports another crate. Depend on that crate directly and your code keeps working, with updates."
lang_code: "EN"
locale_path: "/"
label_skip: "Skip to main content"
label_home: "Mini Functions home"
label_menu: "Menu"
label_nav: "Primary"
label_langs: "Language"
label_theme: "Colour theme"
label_theme_light: "Light"
label_theme_dark: "Dark"
label_theme_system: "System"
nav_home_label: "Home"
nav_functions_label: "Functions"
nav_qrcode_label: "QR codes"
nav_about_label: "About"
foot_library: "Library"
foot_docs: "API reference"
foot_project: "Project"
foot_source: "Source code"
foot_releases: "Releases"
foot_readme: "README"
foot_site: "This site"
foot_site_source: "Website source"
foot_sitemap: "Sitemap"
foot_licence: "Mini Functions is free software under the Apache License 2.0 or the MIT licence, at your option."
foot_built: "Built with"
cta_primary: "Choose a replacement"
cta_secondary: "API on docs.rs"
cta_source: "Source on GitHub"
cta_home: "Go to the home page"
nav_functions: "true"
alt_en: "/functions/"
en_current: " aria-current=\"true\""
alt_de: "/de/functions/"
de_current: ""
alt_es: "/es/functions/"
es_current: ""
alt_fr: "/fr/functions/"
fr_current: ""
brand_name: "Mini Functions"
brand_word: "Mini"
brand_word_accent: " Functions"
logo_url: "https://cloudcdn.pro/mini-functions/v1/logos/mini-functions.svg"
logo_width: "32"
logo_height: "32"
favicon_url: "https://cloudcdn.pro/mini-functions/v1/logos/mini-functions.svg"
og_image_url: "https://cloudcdn.pro/mini-functions/v1/github/github-mini-functions.png"
og_image_width: "3021"
og_image_height: "1597"
software_name: "mini-functions"
software_description: "A Rust library of utility and wrapper functions. Version 0.0.13 is the final release; the crate is deprecated and no longer maintained."
software_language: "Rust"
software_platform: "Rust 1.89 or later"
software_version: "0.0.13"
license_json: "[\"https://www.apache.org/licenses/LICENSE-2.0\", \"https://opensource.org/licenses/MIT\"]"
repo_url: "https://github.com/sebastienrousseau/mini-functions"
releases_url: "https://github.com/sebastienrousseau/mini-functions/releases"
readme_url: "https://github.com/sebastienrousseau/mini-functions/blob/main/README.md"
docs_url: "https://docs.rs/mini-functions"
package_url: "https://crates.io/crates/mini-functions"
package_label: "crates.io"
site_repo_url: "https://github.com/sebastienrousseau/minifunctions.github.io"
author_url: "https://sebastienrousseau.com/"
author_same_as: "https://github.com/sebastienrousseau"
copyright_years: "2022-2026"
copyright_holder: "Sebastien Rousseau"
copyright_url: "https://sebastienrousseau.com/"
---
## Modules in 0.0.13

| Module | What it does | Re-exports | Use instead |
| --- | --- | --- | --- |
| `claims` | JSON Web Token claims | `cclm` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `common` | Mathematical and cryptographic constants | `cmn` | [`cmn`](https://crates.io/crates/cmn) |
| `date` | Parse, check and format dates and times | `dtt` | [`dtt`](https://crates.io/crates/dtt) |
| `errors` | Error types | `idk` | No named replacement |
| `hash` | Password hashing and verification | `hsh` | [`hsh`](https://crates.io/crates/hsh) |
| `jwt` | JSON Web Tokens | `cjwt` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `logs` | Application logs in several formats | `rlg` | [`rlg`](https://crates.io/crates/rlg) |
| `md5` | MD5 digests | `mdg` | [`md-5`](https://crates.io/crates/md-5) |
| `qr` | QR codes as PNG or SVG | `qrc` | [`qrc`](https://crates.io/crates/qrc) |
| `random` | Random numbers (Mersenne Twister) | `vrd` | [`vrd`](https://crates.io/crates/vrd) |

`cclm`, `cjwt`, `idk` and `mdg` live in the mini-functions repository and
end with it. The other six are separate crates with their own releases.

## Moving a module

Swap the dependency, then the import path. For dates:

```shell
cargo remove mini-functions
cargo add dtt
```

```rust
// Before
use mini_functions::date::DateTime;
// After
use dtt::DateTime;
```

The type is the same one, so the rest of the code does not change.

## Two cautions

- **Random numbers.** `vrd` uses the Mersenne Twister, which is not a
  cryptographically secure generator. Do not use it for keys, tokens or
  passwords.
- **MD5.** MD5 is broken as a security hash. Keep it for checksums and
  compatibility with older systems only.
