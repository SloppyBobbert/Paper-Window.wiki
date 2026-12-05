# Supported Sites

Behavior verified signed-out in desktop Firefox 161.0. Paper Window inspects only what the site has already rendered into the active tab DOM; it never scrapes private APIs, injects background requests, or bypasses sign-in or paywalls.

## Behavior summary

| Site | First Click Behavior | Second Click / Direct Extraction | Limitations & Refusal Conditions |
| :--- | :--- | :--- | :--- |
| **Pinterest (pin)** | Opens Guest View directly, even beneath `fullPageSignupModal` | Extracts photo, title, balanced caption, and cleanest outbound source link (`Visit`, `Recipe`, `View`, etc.) | Shows only outbound links already present in the public pin DOM |
| **Pinterest (board)** | Opens Guest View directly | Renders masonry board thumbnails (up to 24 cards), keyboard lightbox, and any public `/pin/<id>/` links | Server-withheld boards omit `/pin/` `href`s; Guest View displays preview thumbnails with an explicit notice |
| **Instagram (post)** | Activates Instagram's icon-only `Close` (`svg[aria-label="Close"]`) | Extracts largest rendered post image (`naturalWidth >= 300`, excluding profile pictures) and cleaned multiline caption | Hidden comment drawers and login-gated replies are excluded |
| **Instagram (profile)** | Activates `Close` if modal is open | Extracts loaded `/p/` and `/reel/` thumbnails into a uniform 4:5 grid with cleaned alt text and `Open post` links | Extracts only posts currently rendered in the DOM |
| **Reddit** | Dismisses `<auth-flow-modal>` open shadow-DOM close button when present | Extracts `<shreddit-post>` title, `r/subreddit · u/author` byline, body paragraphs (or photo on image-only posts), stripping query params | Clipped posts open as a `Preview` (click "Read more" on Reddit, then click icon again); age/mature blocks return `Sign-in required` |
| **TikTok (profile / video)** | Dismisses optional `#login-modal` close or `Skip` controls while ignoring tiny `Unmute` tooltip | Extracts visible profile title/handle/bio or public video caption (`[data-e2e="video-desc"]`) | When clicking `Skip` on a video triggers TikTok's secondary `"When's your birthday?"` age prompt, Paper Window refuses at `Sign-in required` |
| **X (post / profile)** | Dismisses promotional reply/signup `[role="dialog"]` via `[data-testid="app-bar-close"]` or `[aria-label="Close"]` | Extracts `Post by @handle` text (legacy `tweetText` and modern `<article>` DOM) and CORS-readable media | Cross-origin `pbs.twimg.com` media without CORS `Access-Control-Allow-Origin` headers cannot be copied without host permissions and is omitted |
| **News articles** | Dismisses optional promotional/newsletter dialogs (`Not now`, `Close`, etc.) | Extracts `<main>` / `<article>` `<h1>`, byline, and visible paragraphs into a warm/dark cardless reading sheet (verified on NPR and NYT public previews) | `#gateway-content`, `[data-paywall]`, *"Subscribe to continue reading"*, and scroll-locked gates stop at `Sign-in required` |

## Per-site implementation notes

### Pinterest
- Pin extraction locates `[data-test-id="CloseupMainPin"]`, `[data-test-id="closeup-body-landscape"]`, or `[data-test-id="pin-closeup"]` while excluding `[data-test-id="gated-pin-image"]`, avatars, and legal footer links.
- Outbound source links are scrubbed via `cleanOutboundUrl()` so tracking params (`utm_*`, `fbclid`, `gclid`, `epik`, `mc_*`, `ref_src`, `source`, `igshid`) are removed before opening Guest View.

### Instagram
- `cleanInstagramAlt()` strips boilerplate strings (`"Photo by ... on Month DD, YYYY."` and `"May be an image of ..."`) while retaining descriptive captions.
- Single-post hashtags attached to punctuation (`word.#tag`) are automatically separated into their own paragraph block for readability.

### Reddit
- `<auth-flow-modal>` uses an open `ShadowRoot`; both `isPromotionalPrompt()` and the dismiss search inspect `prompt.shadowRoot`, and `onScreen()` uses `ShadowRoot.elementFromPoint()` for accurate hit-testing.
- Scroll-locked mature/NSFW overlays trigger `Sign-in required`.

### TikTok & X
- Modern X posts may omit `data-testid="tweet"` and `data-testid="tweetText"` in logged-out views; `extractXTweetText()` cleans header handle/date prefixes and trailing `View media` / `ALT` / engagement lines cleanly.
- Signed-out TikTok video pages on fresh profiles often chain a dismissible `Log in to TikTok` prompt (`Skip`) directly into a non-dismissible birthday/age verification modal (`"When's your birthday?"`). Consistent with Paper Window's rules, the second click stops at `Sign-in required` rather than attempting to spoof or submit an age check.
