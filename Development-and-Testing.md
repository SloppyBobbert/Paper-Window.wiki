# Development and Testing

Requires Node.js `^20.19.0 || >=22.12.0`, desktop Firefox 142+ (tested on 161.0), `geckodriver` on `PATH`, and Python 3.

## Commands (`package.json`)

```bash
npm run typecheck   # tsc --noEmit
npm run build       # vite build -> dist/
npm run lint        # web-ext lint --source-dir dist
npm run release     # typecheck + build + lint + package web-ext-artifacts/paper-window.zip
npm test            # run tests/firefox_test.py in headless Firefox against dist/
```

`vite.config.ts` disables minification because Firefox serializes `extract()` directly into active tabs without enclosing module scope.

Run tests against the packaged archive in a visible Firefox window:

```bash
PAPER_WINDOW_HEADED=1 PAPER_WINDOW_ADDON=web-ext-artifacts/paper-window.zip FIREFOX_BINARY=/Applications/Firefox.app/Contents/MacOS/firefox npm test
```

## Regression coverage (`tests/firefox_test.py`)

Runs against local HTML/SVG fixtures in `tests/fixtures/` inside real Firefox:

1. Guest-control dismissal (`newsletter`), labeled Preview excerpts, and hidden/clipped text exclusion.
2. Board-to-pin flow under a promotional dialog: keyboard lightbox, focus restoration, single-card `.lightbox-nav[hidden]` hiding, outbound links, multiline `<br>` / `display: block` / `<pre>` + blurred/clipped filtering, `"Pinwheel crackers"` whole-word kind-tag check, and sign-in refusal.
3. Public article fallback, one-use session expiry on reload, and untouched source DOM.
4. Positive/negative signup regressions, subscribe refusals, and sensitive query-param stripping (`token`, `password`, `email`, `redirect`).
5. Reddit `<shreddit-post>` clipped vs expanded flow, TikTok profile + Instagram SVG-close dismissal, and NYT `#gateway-content` paywall handling.
6. Mobile `390×740` viewport width check, light/dark theme switching, and `>= 44px` action targets.

Run `npx web-ext run --source-dir dist --firefox /Applications/Firefox.app/Contents/MacOS/firefox` for manual testing with auto-reload.
