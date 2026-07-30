# azf.no

Static landing page for `azf.no`, the internal domain for Arne Skaar Fismen.

A single `index.html` with inlined CSS and self-hosted IBM Plex fonts — no build
step, no dependencies.

## Layout

    index.html   the page
    _headers     Cloudflare Pages cache headers
    fonts/       IBM Plex Sans (400/500) + IBM Plex Mono (500), Latin1 subsets

## Local preview

    python3 -m http.server 8000

Then open <http://localhost:8000>.

## Deploy

Cloudflare Pages, connected to this repo:

- Build command: *(none)*
- Build output directory: `/`

## Fonts

IBM Plex, licensed under the SIL Open Font License 1.1 — see
[`fonts/LICENSE.txt`](fonts/LICENSE.txt). Subsets taken from the
`@ibm/plex-sans` and `@ibm/plex-mono` npm packages (v1.1.0).
