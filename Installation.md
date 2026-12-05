# Installation

Requires desktop Firefox 142 or newer (`strict_min_version: "142.0"` in `public/manifest.json`).

## Download prebuilt release

Download `paper-window-0.1.1.xpi` or `paper-window-0.1.1.zip` from [Releases (`v0.1.1`)](https://github.com/SloppyBobbert/Paper-Window/releases/latest) (mirrored in `release/` under unversioned filenames `paper-window.xpi`, `paper-window.zip`, and `SHA256SUMS`).

### Standard Firefox

Because this release is not signed through Mozilla Add-ons (AMO), standard Firefox loads it per session as a temporary add-on:

1. Download `paper-window-0.1.1.xpi` or `paper-window-0.1.1.zip`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and select the downloaded archive.
4. Click the Paper Window toolbar icon on an interrupted public page.

### Firefox Developer Edition and Nightly

Developer Edition and Nightly allow persistent unsigned installs:

1. Open `about:config` and set `xpinstall.signatures.required` to `false`.
2. Open `about:addons`, click the gear icon, and choose **Install Add-on From File…**
3. Select `paper-window-0.1.1.xpi`.

## Checksums

Verify downloads against `SHA256SUMS`:

```bash
shasum -a 256 -c SHA256SUMS
```

Expected digest for `0.1.1`:

```text
891190ff58a7faa1db58d58e43bfdda6f3ef25087e4a9c4e4ac9cbad734581e4
```

## Build from source

```bash
git clone https://github.com/SloppyBobbert/Paper-Window.git
cd Paper-Window
npm ci
npm run release
```

Load `dist/manifest.json` or `web-ext-artifacts/paper-window.zip` in `about:debugging#/runtime/this-firefox`.
