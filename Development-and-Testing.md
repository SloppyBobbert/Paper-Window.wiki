# Development and Testing

Everything needed to modify, package, debug, and test Paper Window locally against desktop Firefox.

## Prerequisites

- **Node.js**: `^20.19.0 || >=22.12.0` (`npm ci` installs TypeScript, Vite, `@types/firefox-webext-browser`, and `web-ext`)
- **Desktop Firefox**: `142.0` or newer (verified against Firefox `161.0`)
- **For `npm test`**: Python 3 and [`geckodriver`](https://github.com/mozilla/geckodriver/releases) on `PATH`
  - macOS (Homebrew): `brew install geckodriver`
  - Linux: install `geckodriver` via your package manager or extract the release binary into `/usr/local/bin`

## NPM scripts (`package.json`)

```bash
npm ci              # install exact dependencies from package-lock.json
npm run typecheck   # tsc --noEmit
npm run build       # vite build -> dist/
npm run lint        # web-ext lint --source-dir dist (requires 0 errors, notices, warnings)
npm run release     # typecheck + build + lint + package web-ext-artifacts/paper-window.zip
npm test            # python3 tests/firefox_test.py in headless Firefox against dist/
```

To mirror a packaged release build in `release/` and refresh checksums:

```bash
cp web-ext-artifacts/paper-window.zip release/paper-window.zip
cp web-ext-artifacts/paper-window.zip release/paper-window.xpi
(cd release && shasum -a 256 paper-window.xpi paper-window.zip > SHA256SUMS)
```

## Live-reloading local Firefox workflow

1. Build `dist/` cleanly once with `npm run build` (or run `npx vite build --watch` in a second terminal while editing).
2. Start an isolated Firefox instance with auto-reload:

```bash
# macOS
npx web-ext run --source-dir dist --firefox /Applications/Firefox.app/Contents/MacOS/firefox

# Linux (firefox on PATH)
npx web-ext run --source-dir dist
```

3. Pin the Paper Window icon from the Firefox Extensions menu and test against real pages or local fixture servers. Every rebuild of `dist/` triggers automatic extension reload in Firefox.

## Automated test suite (`tests/firefox_test.py`)

`tests/firefox_test.py` starts a local HTTP server over `tests/fixtures/` plus `geckodriver --allow-system-access`, installs the extension temporarily, clicks the real toolbar button via Firefox chrome context, and asserts behavior across 6 suites:

| Suite | What it tests |
| :--- | :--- |
| `check_guest_control_and_preview` | In-place promotional modal dismissal (`newsletter`), labeled Preview excerpts, and `[hidden]` / `overflow: hidden` text exclusion |
| `check_board_and_pin_flow` | Board masonry rendering, click-through to pin, keyboard `<dialog>` lightbox (`ArrowLeft` / `ArrowRight` / `Escape`), focus restoration, single-card `.lightbox-nav[hidden]`, multiline (`<br>`, blocks, `<pre>`), blur/clip exclusions, whole-word `"Pinwheel crackers"` kind-tag check, and sign-in refusal |
| `check_article_and_session_expiry` | Public `<article>` fallback, one-use session deletion on tab refresh, and zero DOM mutation / scroll preservation on source tab |
| `check_prompt_regressions_and_privacy` | Coexisting signup banners vs empty signup gates, subscribe refusals, and stripping `token`, `password`, `email`, `redirect`, `#FRAGMENT`, and invalid routing keys |
| `check_main_sites_regressions` | Reddit `<shreddit-post>` clipped vs expanded flow, Reddit `<auth-flow-modal>` shadow-DOM close, TikTok `@nasa` + Instagram SVG-close dismissal, legacy & modern X tweet/dialog dismissal, and NYT `#gateway-content` paywall |
| `check_view_layout` | Mobile `390×740` layout (`innerWidth === scrollWidth`), light/dark `colorScheme` switching, and `>= 44px` interactive footer target |

### Test environment variables

| Variable | Default | Purpose |
| :--- | :--- | :--- |
| `PAPER_WINDOW_HEADED` | `0` (headless) | Set `1` to launch a visible Firefox window during tests |
| `PAPER_WINDOW_ADDON` | `dist` | Path relative to repo root (`dist` directory or `web-ext-artifacts/paper-window.zip`) |
| `FIREFOX_BINARY` | Firefox default | Custom Firefox binary path (e.g. `/Applications/Firefox.app/Contents/MacOS/firefox`) |
| `GECKODRIVER` | `geckodriver` on `PATH` | Custom `geckodriver` binary path |

Example testing the final packaged zip visibly:

```bash
PAPER_WINDOW_HEADED=1 PAPER_WINDOW_ADDON=web-ext-artifacts/paper-window.zip npm test
```

## Continuous integration (`.github/workflows/ci.yml`)

Every push and pull request targeting `main` runs on `ubuntu-latest` with Node 22 and Firefox:

```yaml
npm ci
npm run release
npm test
```
