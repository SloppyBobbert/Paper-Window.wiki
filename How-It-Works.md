# How It Works

Paper Window is built as a minimal Manifest V3 extension with three runtime TypeScript modules (plus shared types in `src/view.ts`):

## 1. Toolbar trigger (`src/background.ts`)

Clicking the browser action runs `extract()` in the active tab via `browser.scripting.executeScript`.

- If `extract()` dismissed a native guest/close control on the page (`{ kind: "continued" }`), nothing else opens—you remain on the page.
- Otherwise, the extracted `GuestView` payload is saved under a random `crypto.randomUUID()` key in `browser.storage.session`, and a new tab opens `viewer.html#<uuid>`.

## 2. DOM extractor (`src/extract.ts`)

Firefox serializes `extract()` standalone into the active page context, so all helper utilities stay self-contained inside `extract()`:

1. **Promotional prompt triage**: Scans `dialog[open]`, `[role="dialog"]`, `[aria-modal="true"]`, and `#gateway-content` via `dialogSelector`, and excludes `dialog`, `[role="dialog"]`, `[aria-modal="true"]`, `[data-test-id="fullPageSignupModal"]`, and `[data-test-id="giftWrap"]` ancestors via `outsideDialog()` when extracting content.
   - Hard restrictions (*"Subscribe to continue"*, *"Sign in to continue"*, *"Members only"*, *"Confirm your age"*, `#gateway-content`) immediately return `reason: "signin"`.
   - Promotional prompts offering an explicit dismiss/skip/close/guest button (including SVG close buttons) click that control and return `{ kind: "continued" }`.
2. **Per-node visibility & block awareness (`visible`, `collectText`, `renderedBlock`)**:
   - Filters out `[hidden]`, `[aria-hidden="true"]`, `[inert]`, `clip` / `clip-path`, `mask-image`, `filter: blur(...)`, offscreen elements, overflow-clipped ranges, and nodes occluded behind active prompts (`exposed()`).
   - Preserves `<br>`, CSS block transitions (`getComputedStyle(node).display` non-`inline*`/`contents`), child `<p>` breaks, and `<pre>` / `break-spaces` newlines inside captions.
3. **Site adapters + fallback**: Handles Pinterest pins/boards, Instagram posts/profiles (via `cleanInstagramAlt()`), Reddit `<shreddit-post>`, TikTok profiles/captions, regression fixtures, and general `<article>`/`<main>` reading view.
4. **Anonymous image copying (`copyImage`)**: Copies already-rendered images via canvas (`webp` at quality `0.9`, max dimension `1200px`), fetching with `{ mode: "cors", credentials: "omit", cache: "reload" }` when cross-origin taint prevents direct pixel readback.

## 3. Isolated Guest View (`viewer.html`, `src/viewer.ts`, `src/viewer.css`)

- Reads the UUID key from `location.hash`, fetches and immediately deletes it from `browser.storage.session` (one-use payload).
- Adapts automatically to `prefers-color-scheme` (`light` `#f6f4ef` / `dark` `#141311`).
- Enforces strict DOM rendering (`textContent`, validated `http:`/`https:` links without credentials, `rel="noopener noreferrer"`, and `data:image/(webp|png);base64,` images only).
- Renders keyboard-accessible `<dialog>` lightbox navigation (`ArrowLeft`, `ArrowRight`, `Escape`, focus restoration) when enlargeable images (`width >= 360 || max >= 600`) exist.
