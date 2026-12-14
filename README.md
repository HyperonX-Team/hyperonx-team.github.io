# HyperonX — hyperonx-team.github.io

The HyperonX landing site, served at `https://hyperonx-team.github.io/`.

This repository now hosts the **React site** (built from `hyperonx-site`) as the
organization root page. The previous hand-written static site is preserved
unchanged in [`legacy/`](./legacy/) and still browsable at
`https://hyperonx-team.github.io/legacy/`.

## How this is built

The source lives in `HyperonX-Team/hyperonx-site` and is a Vite + React + TypeScript
app that compiles to a **single self-contained `index.html`** via
`vite-plugin-singlefile`. This repository holds only the built output.

There is no build step here. GitHub Pages serves the committed files directly
(legacy build, `main` branch, root path). `.nojekyll` is committed so Jekyll
never processes it.

## Updating the site

```sh
# in the source repository
git clone https://github.com/HyperonX-Team/hyperonx-site.git
cd hyperonx-site
npm install --include=dev
npm run build          # writes dist/

# copy the build into this repo at the root
cp -r dist/* ../hyperonx-team.github.io/
cd ../hyperonx-team.github.io
git add -A && git commit -m "site: update" && git push
```

## Structure

```
.
├── index.html                the whole site (HTML + CSS + JS inlined, ~305 KB)
├── mark.svg                  favicon / site mark
├── pulse.mp3                 ambient audio toggle
├── licenses/                 font licenses (Anton, Host Grotesk, IBM Plex Mono)
├── images/                   *.webp illustrations (+ legacy *.jpg, kept)
├── fonts/                    legacy self-hosted woff2, kept
├── legacy/                   the previous static site, preserved as-is
└── .nojekyll
```

All asset references are relative (`./fonts/...`, `./images/...`), so the site
works at the root path and under any subpath without reconfiguration.

## The other deployment

`HyperonX-Team/hyperonx-site` is still published at
`https://hyperonx-team.github.io/hyperonx-site/` by its own Pages workflow.
That is a separate deployment of the same source and is unaffected by this
repository.

## Verification

The committed build was rendered in a headless browser before pushing: no
console errors, both images load, fonts resolve, page height ~6,600 px.
