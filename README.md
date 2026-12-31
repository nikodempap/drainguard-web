# DRAIN GUARD - ACID BUNKER (web build)

Play in a browser: https://nikodempap.github.io/drainguard-web/

Every page open starts a clean run. The custom HTML shell (`v2/web/shell.html` in the game
repo) clears browser storage and deletes the IndexedDB `/userfs` database (Godot's `user://`,
where the old run was saved) before the engine starts. The build has no service worker.

This repo hosts the Godot 4.7.2 single-threaded web export, published with GitHub Pages.
The `Deploy web build to GitHub Pages` workflow (`.github/workflows/deploy.yml`) downloads the
release zip `https://files.catbox.moe/h845nz.zip`, checks its MD5
`758d3a5f300594f4b32163a749600656`, unzips it, pushes the files to the `gh-pages` branch and
deploys the live site with `actions/deploy-pages`.

Single-threaded export: no COOP/COEP headers and no SharedArrayBuffer are needed.
