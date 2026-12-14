---
name: "Mini Functions"
short_name: "Mini Functions"
author: "Sebastien Rousseau"
date: "2026-12-08"
layout: "page"
language: "es-ES"
translation_key: "about"
schema: "page"
changefreq: "monthly"
title: "Acerca de Mini Functions, biblioteca de Rust"
description: "Mini Functions nació en 2022 como un crate para tareas comunes en Rust. Qué cubría, por qué se retira y dónde están su código y sus licencias."
keywords: "acerca de mini-functions, Sebastien Rousseau, biblioteca de Rust, obsoleta, licencia"
eyebrow: "Acerca de"
headline: "Acerca de Mini Functions"
lead: "Una biblioteca de Rust con funciones de utilidad y envoltorio de Sebastien Rousseau, publicada entre 2022 y 2026."
lang_code: "ES"
locale_path: "/es/"
label_skip: "Saltar al contenido principal"
label_home: "Inicio de Mini Functions"
label_menu: "Menú"
label_nav: "Principal"
label_langs: "Idioma"
label_theme: "Tema de color"
label_theme_light: "Claro"
label_theme_dark: "Oscuro"
label_theme_system: "Sistema"
nav_home_label: "Inicio"
nav_functions_label: "Funciones"
nav_qrcode_label: "Códigos QR"
nav_about_label: "Acerca de"
foot_library: "Biblioteca"
foot_docs: "Referencia de la API"
foot_project: "Proyecto"
foot_source: "Código fuente"
foot_releases: "Versiones"
foot_readme: "README"
foot_site: "Este sitio"
foot_site_source: "Código del sitio"
foot_sitemap: "Mapa del sitio"
foot_licence: "Mini Functions es software libre bajo la Apache License 2.0 o la licencia MIT, a su elección."
foot_built: "Hecho con"
cta_primary: "Elegir un sustituto"
cta_secondary: "API en docs.rs"
cta_source: "Código en GitHub"
cta_home: "Ir a la página de inicio"
nav_about: "true"
alt_en: "/about/"
en_current: ""
alt_de: "/de/about/"
de_current: ""
alt_es: "/es/about/"
es_current: " aria-current=\"true\""
alt_fr: "/fr/about/"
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
## Qué era

Mini Functions reunía tareas comunes tras una sola dependencia: fechas y
horas, hash de contraseñas, registros, códigos QR, números aleatorios,
JSON Web Tokens y sus claims, resúmenes MD5 y constantes compartidas. Cada
módulo reexportaba un crate más pequeño, de modo que un solo
`use mini_functions::*;` lo incluía todo.

## Situación actual

En noviembre de 2026 su autor publicó la 0.0.13 como última versión y dejó
de mantener la biblioteca. La [página de funciones](/es/functions/) indica
el crate que debe usar para cada módulo.

> **No use `cjwt::JWT::validate`**, que `mini-functions` reexporta. Nunca verificó un token: un token firmado correctamente se rechazaba siempre, y un token con un solo punto provocaba un pánico. En 0.0.13 devuelve siempre un error. Use en su lugar el crate [`jsonwebtoken`](https://crates.io/crates/jsonwebtoken).

## Licencia

Mini Functions tiene doble licencia:
[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) y
[licencia MIT](https://opensource.org/licenses/MIT), a su elección.

## Este sitio web

El sitio se genera con [SSG](https://static-site-generator.com/) a partir
del repositorio
[minifunctions.github.io](https://github.com/sebastienrousseau/minifunctions.github.io).
No usa cookies ni herramientas de analítica.
