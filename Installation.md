# Installation

Requires desktop **Firefox 142+** (`strict_min_version: "142.0"` in `public/manifest.json`).

## Download prebuilt release

Grab either archive from **[Releases (`v0.1.0`)](https://github.com/SloppyBobbert/Paper-Window/releases/latest)** (the repository's `release/` directory also mirrors identical builds using the unversioned filenames `paper-window.xpi`, `paper-window.zip`, and `SHA256SUMS`):

- `paper-window-0.1.0.xpi` — packaged extension archive for Firefox
- `paper-window-0.1.0.zip` — identical archive for temporary add-on loading
- `SHA256SUMS` — SHA-256 verification checksums

### Standard Firefox (Temporary Add-on)

Because this build is not signed through Mozilla Add-ons (AMO), standard Firefox Release loads it as a temporary add-on per browser session:

1. Download `paper-window-0.1.0.xpi` or `paper-window-0.1.0.zip`.
2. Open `about:debugging#/runtime/this-firefox` in Firefox.
3. Click **Load Temporary Add-on…** and select the downloaded file.
4. Click the **Paper Window** icon in the toolbar on an interrupted public page.

### Firefox Developer Edition or Nightly (persistent unsigned install)

Developer Edition and Nightly allow installing unsigned `.xpi` builds across restarts when signature enforcement is turned off:

1. Open `about:config` and set `xpinstall.signatures.required` to `false`.
2. Open `about:addons` → gear icon → **Install Add-on From File…**
3. Select `paper-window-0.1.0.xpi`.

## Verify checksums

After downloading `paper-window-0.1.0.xpi`, `paper-window-0.1.0.zip`, and `SHA256SUMS` into the same directory:

```bash
shasum -a 256 -c SHA256SUMS
```

Expected digest for `v0.1.0`:

```text
31cc70a623b75fd9dd501c28e14c8da8ec6e5a093342901c3f9a7e357aa15828
```

## Build from source

```bash
git clone -b guest-view https://github.com/SloppyBobbert/Paper-Window.git
cd Paper-Window
npm ci
npm run release
```

This runs TypeScript typechecking, bundles the extension into `dist/`, lints with `web-ext`, and writes `web-ext-artifacts/paper-window.zip`. Load either `dist/manifest.json` or `web-ext-artifacts/paper-window.zip` in `about:debugging#/runtime/this-firefox`.
