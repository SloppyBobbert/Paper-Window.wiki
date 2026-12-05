# Privacy and Security

Paper Window is engineered to inspect less, store less, and isolate everything rendered inside Guest View.

## Manifest permissions (`public/manifest.json`)

```json
"permissions": ["activeTab", "scripting", "storage"],
"browser_specific_settings": {
  "gecko": {
    "id": "paper-window@local",
    "strict_min_version": "142.0",
    "data_collection_permissions": { "required": ["none"] }
  }
}
```

- **`activeTab`**: Grants temporary access exclusively to the current tab at the moment the user clicks the Paper Window toolbar button.
- **`scripting`**: Allows one-shot injection of `extract()` into that tab. There are **no permanent content scripts**.
- **`storage`**: Used exclusively for transient, in-memory `browser.storage.session` handoff between `background.ts` and `viewer.ts`.
- **No `<all_urls>` or host permissions**: Paper Window cannot read tabs in the background and cannot bypass site CORS policies to silently proxy arbitrary cross-origin assets.

## Extension Content Security Policy (`viewer.html`)

```text
default-src 'none'; script-src 'self'; style-src 'self'; img-src data:; base-uri 'none'; form-action 'none'; object-src 'none'
```

| Directive | Effect |
| :--- | :--- |
| `default-src 'none'` | Blocks all network connections, `fetch`, XHR, WebSockets, fonts, and media by default |
| `script-src 'self'` | Permits only Paper Window's bundled `viewer.js`; blocks inline or injected scripts |
| `style-src 'self'` | Permits only Paper Window's local bundled stylesheet |
| `img-src data:` | Guarantees Guest View never pings remote image servers after opening; only sanitized local data URLs render |
| `base-uri 'none'; form-action 'none'; object-src 'none'` | Prevents base-tag hijacking, form exfiltration, and plugin embeds |

## Sanitization & session isolation

- **Strict DOM rendering (`src/viewer.ts`)**: All text nodes are assigned via `.textContent` — never `innerHTML`. Links are parsed with `URL.parse()` and accepted only for `http:` / `https:` protocols without embedded credentials (`username` / `password`), opening with `rel="noopener noreferrer"`. Images are accepted only if they match `/^data:image\/(?:webp|png);base64,/`.
- **Source query-string minimization (`src/extract.ts`)**: Source URLs drop arbitrary query strings and fragments (`token`, `password`, `email`, `redirect`, etc.), preserving only allowlisted numeric routing keys (`id`, `page`, `p`, up to 12 digits) and locale codes (`lang`, `locale`, e.g., `en` or `en-US`).
- **Outbound tracker stripping**: `cleanOutboundUrl()` strips `utm_*`, `fbclid`, `gclid`, `epik`, `mc_*`, `ref_src`, `source`, and `igshid` query parameters from publisher links.
- **Credential-free image copies**: When an already-rendered image needs CORS readback in `copyImage()`, it fetches with `{ mode: "cors", credentials: "omit", cache: "reload" }` so site session cookies are never sent, and aborts after 4 seconds.
- **One-use storage keys**: `background.ts` stores payloads under `crypto.randomUUID()`, and `viewer.ts` deletes the entry immediately upon reading it — preventing sensitive page snippets from sitting in session storage or surviving a reload. If `executeScript` fails on a restricted tab, `background.ts` never exposes `tab.url`.
