# azf.no

Static landing page for `azf.no`, the internal domain for Arne Skaar Fismen.

Static HTML with self-hosted IBM Plex fonts — no build step, no dependencies.

Styled after Mac OS System 7: pinstriped title bar, close box, hard 1px borders
and unblurred drop shadows, on a dithered checkerboard desktop. The palette is
near-monochrome and warmed slightly toward beige; nothing is pure black or
pure white.

## Layout

    index.html   the page
    404.html     not-found page, same window chrome
    style.css    shared styles and @font-face rules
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
