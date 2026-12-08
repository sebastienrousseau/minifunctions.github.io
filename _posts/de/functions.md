---
name: "Mini Functions"
short_name: "Mini Functions"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "de-DE"
translation_key: "functions"
schema: "page"
changefreq: "monthly"
title: "Funktionen und ihr Ersatz | Mini Functions"
description: "Die zehn Module von mini-functions 0.0.13, das Crate, das jedes davon re-exportiert, und das Crate, das Sie jetzt stattdessen einbinden."
keywords: "mini-functions Module, Rust-Crates, cmn, dtt, hsh, qrc, rlg, vrd, jsonwebtoken, md-5, Migration"
eyebrow: "Funktionen"
headline: "Zehn Module und ihr Ersatz"
lead: "Jedes Modul von mini-functions re-exportiert ein anderes Crate. Binden Sie dieses direkt ein, und Ihr Code funktioniert weiter, mit Updates."
lang_code: "DE"
locale_path: "/de/"
label_skip: "Zum Hauptinhalt springen"
label_home: "Mini Functions Startseite"
label_menu: "Menü"
label_nav: "Hauptnavigation"
label_langs: "Sprache"
label_theme: "Farbschema"
label_theme_light: "Hell"
label_theme_dark: "Dunkel"
label_theme_system: "System"
nav_home_label: "Start"
nav_functions_label: "Funktionen"
nav_qrcode_label: "QR-Codes"
nav_about_label: "Über"
foot_library: "Bibliothek"
foot_docs: "API-Referenz"
foot_project: "Projekt"
foot_source: "Quellcode"
foot_releases: "Versionen"
foot_readme: "README"
foot_site: "Diese Website"
foot_site_source: "Quellcode der Website"
foot_sitemap: "Sitemap"
foot_licence: "Mini Functions ist freie Software unter der Apache License 2.0 oder der MIT-Lizenz, nach Ihrer Wahl."
foot_built: "Erstellt mit"
cta_primary: "Ersatz auswählen"
cta_secondary: "API auf docs.rs"
cta_source: "Quellcode auf GitHub"
cta_home: "Zur Startseite"
nav_functions: "true"
alt_en: "/functions/"
en_current: ""
alt_de: "/de/functions/"
de_current: " aria-current=\"true\""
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
## Module in 0.0.13

| Modul | Aufgabe | Re-exportiert | Stattdessen |
| --- | --- | --- | --- |
| `claims` | Claims für JSON Web Tokens | `cclm` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `common` | Mathematische und kryptografische Konstanten | `cmn` | [`cmn`](https://crates.io/crates/cmn) |
| `date` | Datum und Uhrzeit parsen, prüfen und formatieren | `dtt` | [`dtt`](https://crates.io/crates/dtt) |
| `errors` | Fehlertypen | `idk` | Kein benannter Ersatz |
| `hash` | Passwort-Hashing und -Prüfung | `hsh` | [`hsh`](https://crates.io/crates/hsh) |
| `jwt` | JSON Web Tokens | `cjwt` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `logs` | Anwendungslogs in mehreren Formaten | `rlg` | [`rlg`](https://crates.io/crates/rlg) |
| `md5` | MD5-Prüfsummen | `mdg` | [`md-5`](https://crates.io/crates/md-5) |
| `qr` | QR-Codes als PNG oder SVG | `qrc` | [`qrc`](https://crates.io/crates/qrc) |
| `random` | Zufallszahlen (Mersenne Twister) | `vrd` | [`vrd`](https://crates.io/crates/vrd) |

`cclm`, `cjwt`, `idk` und `mdg` liegen im Repository von mini-functions und
enden mit ihm. Die anderen sechs sind eigene Crates mit eigenen Versionen.

## Ein Modul umstellen

Tauschen Sie die Abhängigkeit, dann den Importpfad. Für Datumswerte:

```shell
cargo remove mini-functions
cargo add dtt
```

```rust
// Vorher
use mini_functions::date::DateTime;
// Nachher
use dtt::DateTime;
```

Es ist derselbe Typ, der übrige Code bleibt also unverändert.

## Zwei Hinweise

- **Zufallszahlen.** `vrd` verwendet den Mersenne Twister, der kein
  kryptografisch sicherer Generator ist. Nutzen Sie ihn nicht für
  Schlüssel, Tokens oder Passwörter.
- **MD5.** MD5 ist als Sicherheits-Hash gebrochen. Verwenden Sie es nur
  für Prüfsummen und für die Kompatibilität mit älteren Systemen.
