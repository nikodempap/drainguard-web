# DRAIN GUARD - ACID BUNKER (web build)

Play in a browser: https://nikodempap.github.io/drainguard-web/

This repo hosts only the Godot 4.7.2 single-threaded web export, published with GitHub Pages.
The `Deploy web build to GitHub Pages` workflow (`.github/workflows/deploy.yml`) downloads the
release zip `https://files.catbox.moe/o77x0x.zip`, checks its MD5
`678b3da8389d824f523ab41e9c546079`, unzips it and deploys it with `actions/deploy-pages`.

Single-threaded export: no COOP/COEP headers and no SharedArrayBuffer are needed.
