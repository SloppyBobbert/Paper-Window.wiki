# How It Works

Paper Window is a Manifest V3 extension split across three runtime TypeScript files (`src/background.ts`, `src/extract.ts`, `src/viewer.ts`) and shared types (`src/view.ts`).

## 1. Toolbar trigger (`src/background.ts`)

Clicking the toolbar icon runs `extract()` inside the active tab with `browser.scripting.executeScript`:

- If `extract()` dismissed a guest or close control on the page (`{ kind: "continued" }`), nothing else opens.
- Otherwise, `background.ts` stores the `GuestView` payload under a random UUID in `browser.storage.session` and opens `viewer.html#<uuid>`.

## 2. DOM extractor (`src/extract.ts`)

Because Firefox serializes `extract()` standalone into the active tab, all helper functions live inside `extract()`:

1. `dialogSelector` scans `dialog[open]`, `[role="dialog"]`, `[aria-modal="true"]`, `#gateway-content`, `auth-flow-modal`, and `#login-modal` (ignoring tiny non-modal tooltips such as TikTok's mute/unmute badge). Hard paywalls and age/login gates return `reason: "signin"`, while promotional modals with an explicit close/skip/guest button (including open shadow DOM controls) are clicked (`{ kind: "continued" }`). Content extraction ignores dialog ancestors via `outsideDialog()`.
2. `visible()`, `collectText()`, and `renderedBlock()` filter out `[hidden]`, `[aria-hidden="true"]`, `[inert]`, `clip` / `clip-path`, `mask-image`, `filter: blur(...)`, offscreen boxes, overflow-clipped text ranges, and occluded regions behind active prompts, while keeping `<br>`, block transitions, child `<p>` breaks, and `<pre>` newlines.
3. Site adapters handle Pinterest pins/boards, Instagram posts/profiles (`cleanInstagramAlt()`), Reddit `<shreddit-post>`, TikTok profiles/video captions, X posts/profiles, test fixtures, and generic `<article>` / `<main>` pages.
4. `copyImage()` draws rendered images to canvas as WebP (`0.9` quality, max `1200px`), retrying cross-origin images via `fetch(..., { mode: "cors", credentials: "omit", cache: "reload" })` when canvas readback is tainted.

## 3. Extension viewer (`viewer.html`, `src/viewer.ts`, `src/viewer.css`)

- Reads the UUID from `location.hash`, fetches and deletes the record from `browser.storage.session`, and clears the hash.
- Adapts to `prefers-color-scheme` (`#f6f4ef` light, `#141311` dark).
- Renders all text with `.textContent`, validates `http:` / `https:` links (no credentials, `rel="noopener noreferrer"`), accepts only `data:image/(webp|png);base64,` images, and provides a keyboard `<dialog>` lightbox when enlargeable images (`width >= 360 || max >= 600`) exist.
