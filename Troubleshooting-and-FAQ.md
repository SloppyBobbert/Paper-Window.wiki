# Troubleshooting and FAQ

## Extension behavior

### Why did Paper Window stop at "Sign-in required"?
Paper Window intentionally refuses to bypass authentication, age verification, or subscription paywalls. Common triggers include:
- **Paywalls & login gates:** Elements such as `#gateway-content`, `[data-paywall]`, or headings/buttons saying *"Subscribe to continue reading"* or *"Sign in to continue reading"*.
- **Locked/non-dismissible modals:** Modals without an explicit close, skip, or guest control, or scroll-locked pages (`overflow-y: hidden`) hiding content server-side.
- **TikTok video age gate:** On signed-out TikTok video links, clicking **Skip** on the login dialog often advances immediately to TikTok's non-dismissible `"When's your birthday?"` age check, so the second click stops honestly at **Sign-in required**.

### Why did a page open "Guest View unavailable"?
- The page was a privileged browser page (`about:*`, `moz-extension:*`), had no readable `<h1>` and body paragraphs after filtering hidden/clipped text, or was a tab where the original one-use viewer tab was reloaded after session deletion.

### Why are some images missing in Guest View (for example on X)?
`viewer.html` enforces `img-src data:` and Paper Window holds **zero host permissions**. When an image sits on a cross-origin CDN that taints `<canvas>` readback and does not return CORS `Access-Control-Allow-Origin` headers for a credential-free fetch (`credentials: "omit"`), Firefox blocks copying its pixel bytes cleanly and Paper Window omits the image rather than fetching it with user cookies or weakening CSP.

### Why does reloading Guest View clear the content?
By design: `src/viewer.ts` deletes the `crypto.randomUUID()` payload from `browser.storage.session` and clears `location.hash` the instant the view renders so extracted content is never retained in extension storage. Click the Paper Window icon on the original tab again to generate a fresh Guest View.

## Local installation & development

### Standard Firefox removed the extension after I restarted the browser
Mozilla requires AMO signing for persistent extensions in standard Firefox, so **Load Temporary Add-on…** lasts for a single browser session. Either re-load the archive via `about:debugging#/runtime/this-firefox` or use **Firefox Developer Edition** / **Nightly** with `xpinstall.signatures.required` set to `false` in `about:config`.

### `npm test` fails with `Set GECKODRIVER or put geckodriver on PATH`
Install `geckodriver` so Python can control Firefox in automated tests:

```bash
# macOS
brew install geckodriver

# Or point directly to the binary
GECKODRIVER=/path/to/geckodriver npm test
```

### `npm test` cannot find Firefox or picks an older version
Pass the explicit Firefox 142+ executable via `FIREFOX_BINARY`:

```bash
FIREFOX_BINARY=/Applications/Firefox.app/Contents/MacOS/firefox npm test
```
