# Privacy and Security

Paper Window is designed to read only what is already on your screen and leak nothing back out.

## Permissions (`public/manifest.json`)

Only three permissions are requested:

- `activeTab` — temporary access to the active tab strictly when you click the toolbar button.
- `scripting` — injects `extract()` on click (zero persistent content scripts).
- `storage` — temporary `browser.storage.session` handoff to `viewer.html`.

`browser_specific_settings.gecko.data_collection_permissions.required` is declared as `["none"]`. There are no `<all_urls>` host permissions, no remote servers, and no analytics.

## Extension Content Security Policy

```text
default-src 'none'; script-src 'self'; style-src 'self'; img-src data:; base-uri 'none'; form-action 'none'; object-src 'none'
```

- Guest View never loads external scripts, stylesheets, or live remote images (`img-src data:` only).
- `src/viewer.ts` creates DOM nodes with `.textContent`, restricts outbound links to `http:` / `https:` with no embedded username/password, opens them with `rel="noopener noreferrer"`, and accepts only `data:image/(webp|png);base64,` payloads.

## URL and Image Hygiene

- **Source URL stripping**: Query parameters on the page URL are dropped except safe numeric pagination (`id`, `page`, `p`) and locale tags (`lang`, `locale`), stripping tokens, emails, passwords, redirects, and tracking parameters.
- **Outbound link cleaning**: `cleanOutboundUrl()` strips common tracking parameters (`utm_*`, `fbclid`, `gclid`, `epik`, `mc_*`, `ref_src`, `source`, `igshid`).
- **Anonymous CORS image fetch**: Cross-origin images that taint canvas readback are fetched strictly with `credentials: "omit"` (`mode: "cors"`), never sending cookies or auth headers.
- **One-use session storage**: `viewer.ts` deletes the UUID key from `browser.storage.session` on initial load; reloading an old Guest View tab expires cleanly instead of caching page data on disk.
- **No crash leak**: If extraction throws in `background.ts`, the fallback error view never falls back to raw `tab.url`.
