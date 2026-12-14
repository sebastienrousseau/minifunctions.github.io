---
name: "Mini Functions"
short_name: "Mini Functions"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "fr-FR"
translation_key: "functions"
schema: "page"
changefreq: "monthly"
title: "Fonctions et leurs remplaçants | Mini Functions"
description: "Les dix modules de mini-functions 0.0.13, le crate que chacun réexporte et le crate à utiliser maintenant que la bibliothèque est obsolète."
keywords: "modules mini-functions, crates Rust, cmn, dtt, hsh, qrc, rlg, vrd, jsonwebtoken, md-5, migration"
eyebrow: "Fonctions"
headline: "Dix modules et leurs remplaçants"
lead: "Chaque module de mini-functions réexporte un autre crate. Dépendez directement de ce crate et votre code continue de fonctionner, avec les mises à jour."
lang_code: "FR"
locale_path: "/fr/"
label_skip: "Aller au contenu principal"
label_home: "Accueil de Mini Functions"
label_menu: "Menu"
label_nav: "Principale"
label_langs: "Langue"
label_theme: "Thème de couleur"
label_theme_light: "Clair"
label_theme_dark: "Sombre"
label_theme_system: "Système"
nav_home_label: "Accueil"
nav_functions_label: "Fonctions"
nav_qrcode_label: "Codes QR"
nav_about_label: "À propos"
foot_library: "Bibliothèque"
foot_docs: "Référence de l'API"
foot_project: "Projet"
foot_source: "Code source"
foot_releases: "Versions"
foot_readme: "README"
foot_site: "Ce site"
foot_site_source: "Code du site"
foot_sitemap: "Plan du site"
foot_licence: "Mini Functions est un logiciel libre sous Apache License 2.0 ou licence MIT, au choix."
foot_built: "Réalisé avec"
cta_primary: "Choisir un remplaçant"
cta_secondary: "API sur docs.rs"
cta_source: "Code sur GitHub"
cta_home: "Aller à l'accueil"
nav_functions: "true"
alt_en: "/functions/"
en_current: ""
alt_de: "/de/functions/"
de_current: ""
alt_es: "/es/functions/"
es_current: ""
alt_fr: "/fr/functions/"
fr_current: " aria-current=\"true\""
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
## Modules de la 0.0.13

| Module | Rôle | Réexporte | À utiliser |
| --- | --- | --- | --- |
| `claims` | Claims JSON Web Token | `cclm` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `common` | Constantes mathématiques et cryptographiques | `cmn` | [`cmn`](https://crates.io/crates/cmn) |
| `date` | Analyser, valider et formater dates et heures | `dtt` | [`dtt`](https://crates.io/crates/dtt) |
| `errors` | Types d'erreur | `idk` | Aucun remplaçant désigné |
| `hash` | Hachage et vérification de mots de passe | `hsh` | [`hsh`](https://crates.io/crates/hsh) |
| `jwt` | JSON Web Tokens | `cjwt` | [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken) |
| `logs` | Journaux d'application en plusieurs formats | `rlg` | [`rlg`](https://crates.io/crates/rlg) |
| `md5` | Empreintes MD5 | `mdg` | [`md-5`](https://crates.io/crates/md-5) |
| `qr` | Codes QR en PNG ou SVG | `qrc` | [`qrc`](https://crates.io/crates/qrc) |
| `random` | Nombres aléatoires (Mersenne Twister) | `vrd` | [`vrd`](https://crates.io/crates/vrd) |

`cclm`, `cjwt`, `idk` et `mdg` vivent dans le dépôt de mini-functions et
s'arrêtent avec lui. Les six autres sont des crates indépendants, avec
leurs propres versions.

## Migrer un module

Changez la dépendance, puis le chemin d'import. Pour les dates :

```shell
cargo remove mini-functions
cargo add dtt
```

```rust
// Avant
use mini_functions::date::DateTime;
// Après
use dtt::DateTime;
```

C'est le même type : le reste du code ne change pas.

## Deux mises en garde

- **Nombres aléatoires.** `vrd` utilise le Mersenne Twister, qui n'est pas
  un générateur cryptographiquement sûr. Ne l'utilisez pas pour des clés,
  des jetons ou des mots de passe.
- **MD5.** MD5 est cassé en tant que hachage de sécurité. Réservez-le aux
  sommes de contrôle et à la compatibilité avec d'anciens systèmes.
