# Privacy and Security

Paper Window reads only the DOM already rendered on screen when you click the toolbar button.

## Permissions (`public/manifest.json`)

The extension requests `activeTab`, `scripting`, and `storage`, and declares `data_collection_permissions.required: ["none"]`. It has no host permissions, no persistent content scripts, no remote backend, and no telemetry.

## Extension CSP

```text
default-src 'none'; script-src 'self'; style-src 'self'; img-src data:; base-uri 'none'; form-action 'none'; object-src 'none'
```

`viewer.html` cannot load remote scripts, styles, or images. `src/viewer.ts` writes strings through `.textContent`, allows only `http:` / `https:` links without embedded credentials (`rel="noopener noreferrer"`), and accepts only `data:image/(webp|png);base64,` images.

## Data handling

- Source query parameters are stripped except numeric pagination (`id`, `page`, `p`) and locale codes (`lang`, `locale`), dropping session tokens, emails, passwords, and redirect parameters.
- `cleanOutboundUrl()` strips common tracking parameters (`utm_*`, `fbclid`, `gclid`, `epik`, `mc_*`, `ref_src`, `source`, `igshid`) from outbound source links.
- Cross-origin image fetches use `credentials: "omit"` (`mode: "cors"`), never sending site cookies.
- Session handoff keys are deleted from `browser.storage.session` as soon as `viewer.ts` reads them. If extraction throws in `src/background.ts`, the error state never exposes `tab.url`.
