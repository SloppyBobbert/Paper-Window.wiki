# How It Works

Paper Window is built from four focused TypeScript runtime files plus an isolated viewer shell (`viewer.html` and `src/viewer.css`). No script runs on web pages automatically; extraction executes only when the user clicks the toolbar icon.

```mermaid
flowchart TD
    A["Toolbar click (src/background.ts)"] --> B["browser.scripting.executeScript(extract)"]
    B --> C{"1. Fixed hard restriction?"}
    C -- Yes --> S["Sign-in required (unavailable: signin)"]
    C -- No --> D{"2. Visible dialogs (dialogSelector)?"}
    D -- Promo with button --> E["Click Close / Skip / Guest -> continued"]
    D -- Non-promo / large gate --> S
    D -- Non-modal promo --> F["Set previewOnly + promptRegions"]
    D -- None / Pinterest pin/board --> G{"3. Large fixed overlay?"}
    G -- Hard fixed blocker --> S
    G -- Clear / Pinterest promo --> H["4-10. Site & fallback adapters"]
    H --> I["Copy visible text & readable WebP images"]
    I --> J["Store GuestView under crypto.randomUUID()"]
    S --> J
    J --> K["Open viewer.html#uuid -> delete session key on read"]
```

## 1. Toolbar handler & function serialization (`src/background.ts`, `vite.config.ts`)

Clicking `browser.action` invokes `browser.scripting.executeScript({ target: { tabId }, func: extract })`:

- Firefox serializes `extract()` as standalone source into the active tab without closing over module-level imports. Every helper inside `src/extract.ts` (`visible`, `exposed`, `onScreen`, `collectText`, `renderedBlock`, `copyImage`, `cleanOutboundUrl`, etc.) is declared inside `extract()`, and `vite.config.ts` sets `minify: false` so bundled helper names remain intact.
- If `extract()` returns `{ kind: "continued" }` after clicking an in-page dismiss button, `background.ts` returns immediately and keeps the user on the original tab.
- Otherwise, `background.ts` writes the returned `GuestView` object into `browser.storage.session` under a fresh `crypto.randomUUID()` key and opens `viewer.html#<uuid>`.
- If `executeScript` throws (for instance, on privileged `about:` or extension pages), `background.ts` falls back to a safe `unavailable` message without copying `tab.url`.

## 2. `GuestView` payload contract (`src/view.ts`)

Every result handed to `viewer.ts` conforms to one of four discriminated union variants:

| Variant | Fields | Used for |
| :--- | :--- | :--- |
| `pin` | `source`, `title`, optional `kindLabel`, `image`, `caption`, `publisher`, `publisherLabel` | Pinterest pins, single-photo Instagram posts, photo-only Reddit posts, photo X posts |
| `board` | `source`, `title`, `cards`, optional `kindLabel`, `layout` (`"uniform"` or `"masonry"`), `subtitle`, `notice` | Pinterest boards, Instagram profile grids |
| `article` \| `preview` | `source`, `title`, `paragraphs`, optional `kindLabel`, `byline`, `summary` | Reddit text posts, TikTok profiles/captions, text X posts, generic articles, labeled previews |
| `unavailable` | `message`, optional `reason` (`"signin"` or `"unavailable"`), `source` | Hard paywalls, login/age gates, non-extractable pages |

## 3. Gate detection & 10-step extraction pipeline (`src/extract.ts`)

1. **Sanitize source URL**: Keeps only `location.origin + location.pathname` plus allowlisted numeric (`id`, `page`, `p`) and locale (`lang`, `locale`) query parameters.
2. **Detect fixed access walls**: Scans `position: fixed` elements matching `hardRestriction` (`subscribe/sign in/log in/register/sign up to continue reading`, `paywall`, `subscription required`, `members only`, `confirm your age`). Any match returns `reason: "signin"` immediately.
3. **Classify active dialogs**: Queries `dialogSelector` (`dialog[open]`, `[role="dialog"]`, `[aria-modal="true"]`, `#gateway-content`, `<auth-flow-modal>`, `#login-modal`). Tiny non-modal tooltips (`role="dialog"` without `aria-modal="true"`, `< 220×100 px`, no restriction text) are ignored so UI hints like TikTok's `Unmute` badge never block dismissal.
   - If any dialog fails `isPromotionalPrompt()` (checked across light DOM and open `shadowRoot`), Paper Window returns `Sign-in required`.
   - Otherwise, it searches buttons and `[role="button"]` elements (including inside open shadow roots and `[data-e2e="modal-close-inner-button"]` / `[data-testid="app-bar-close"]`) matching `Not now`, `Skip`, `Continue as guest`, `No thanks`, `Maybe later`, `Close`, or `Dismiss`. Clicking an on-screen match returns `{ kind: "continued" }`.
   - Non-modal promotional boxes mark `previewOnly = true` and record `promptRegions` so later extraction skips anything underneath them.
4. **Check non-dialog fixed overlays**: Samples viewport center bands (`25%`, `50%`, `75%`). Large unannotated fixed overlays stop at `Sign-in required` (except promotional Pinterest overlays, where the underlying pin DOM remains inspectable).
5. **Run adapters in order**:
   - Local regression fixture adapter (`main[data-paper-window]`)
   - Pinterest pin (`/^\/pin\/\d+/`) and board (`/<user>/<board>/`)
   - Instagram post (`/<user>/p/<id>` or `/reel/<id>`) and profile grid (`/<user>/`)
   - Reddit `<shreddit-post>` (`/*/comments/<id>/`)
   - TikTok video (`/@<user>/video/<id>`) and profile (`/@<user>/`)
   - X post (`/<user>/status/<id>`) and profile (`/<user>/`)
   - Non-modal `previewOnly` fallback
   - Generic `<main>` / `<article>` reader fallback (`[aria-label="Article preview"]`, `section[name="articleBody"]`, `[itemprop="articleBody"]`)

## 4. DOM visibility, text collection & image copying

- **`visible()` & `exposed()`**: Rejects elements inside `[hidden]`, `[aria-hidden="true"]`, `[inert]`, non-matching `checkVisibility()`, `clip` / `clip-path`, `mask-image`, `filter: blur(...)`, off-screen rects, overflow-clipped ranges, or occluded behind `promptRegions`.
- **`collectText()` & `renderedBlock()`**: Walks text nodes and `<br>` elements using `Range.getClientRects()`, verifying every visible glyph rect individually while preserving paragraph breaks (`<p>`), block boundaries, and `pre` / `break-spaces` line endings.
- **`copyImage()`**: Scales rendered `<img>` elements up to `1200px` max dimension on an offscreen `<canvas>` and exports `image/webp` at `0.9` quality. If canvas readback hits a cross-origin taint error, it performs one `fetch(src, { mode: "cors", credentials: "omit", cache: "reload" })` with a 4-second abort timeout; origins without CORS headers are safely omitted.

## 5. Extension viewer (`viewer.html`, `src/viewer.ts`, `src/viewer.css`)

- Reads `location.hash`, fetches and **immediately deletes** the UUID entry from `browser.storage.session`, then clears `location.hash`. Reloading the tab afterwards shows `Guest View unavailable` because the one-use payload is gone.
- Sanitizes every field defensively before rendering: only `.textContent`, only `http:` / `https:` links without embedded credentials (`rel="noopener noreferrer"`), and only `data:image/(webp|png);base64,` image URLs.
- Opens an accessible native `<dialog>` lightbox when enlargeable images (`width >= 360` or max dimension `>= 600`) are present, supporting `ArrowLeft`, `ArrowRight`, `Escape`, and Previous/Next navigation buttons (hidden automatically for single images).
- Uses an editorial warm paper light palette (`#f6f4ef` background, `#191815` ink) and dark charcoal palette (`#141311` background, `#ece8df` ink) controlled automatically via `prefers-color-scheme`.
