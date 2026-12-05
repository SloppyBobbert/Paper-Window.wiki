# Development and Testing

## Prerequisites

- **Node.js** `^20.19.0 || >=22.12.0`
- **Desktop Firefox** `142+` (verified on Firefox `161.0`)
- **geckodriver** on `PATH` (or `GECKODRIVER=/path/to/geckodriver`) and Python 3 for automated Firefox regression tests

## Scripts (`package.json`)

```bash
npm run typecheck   # tsc --noEmit
npm run build       # vite build -> dist/
npm run lint        # web-ext lint --source-dir dist
npm run release     # typecheck + build + lint + web-ext build -> web-ext-artifacts/paper-window.zip
npm test            # runs tests/firefox_test.py in headless Firefox against dist/
```

Note in `vite.config.ts`: `build.minify` is set to `false` because Firefox serializes `extract()` directly into active tabs without enclosing module scope.

## Headed packaged ZIP test

Verify the packaged archive directly inside a visible Firefox window:

```bash
PAPER_WINDOW_HEADED=1 \
PAPER_WINDOW_ADDON=web-ext-artifacts/paper-window.zip \
FIREFOX_BINARY=/Applications/Firefox.app/Contents/MacOS/firefox \
npm test
```

What `tests/firefox_test.py` covers against local fixtures in `tests/fixtures/`:

1. Guest-control dismissal (`newsletter`), labeled **Preview** excerpts, and hidden/clipped text exclusion.
2. Board-to-pin flow under a promotional prompt: keyboard lightbox (`Enter`, `Escape`), focus restoration, single-card `.lightbox-nav[hidden]` hiding, real outbound links, multiline `<br>` / `display: block` / `<pre>` + blurred/clipped caption filtering, and sign-in refusal.
3. Ordinary article fallback, one-use session expiry on reload, and untouched source DOM.
4. Positive/negative signup prompt regressions, subscribe refusals, and sensitive query-param stripping (`token`, `password`, `email`, `redirect`).
5. Reddit `<shreddit-post>` clipped-to-expanded flow, TikTok profile + Instagram SVG-close dismissal, and NYT-style `#gateway-content` paywall handling.
6. Narrow mobile viewport (`390×740`), zero horizontal overflow in light & dark schemes, and `>= 44px` action targets.

## Live manual reload

```bash
npx web-ext run --source-dir dist --firefox /Applications/Firefox.app/Contents/MacOS/firefox
```
