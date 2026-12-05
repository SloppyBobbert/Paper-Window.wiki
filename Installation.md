# Installation

Requires desktop Firefox 142 or newer (`strict_min_version: "142.0"` in `public/manifest.json`).

https://github.com/user-attachments/assets/acbecf51-c551-4045-9d65-6e55223f0543

## Download prebuilt release

Download `paper-window-0.1.2.xpi` or `paper-window-0.1.2.zip` from [Releases (`v0.1.2`)](https://github.com/SloppyBobbert/Paper-Window/releases/latest) (mirrored in `release/` under unversioned filenames `paper-window.xpi`, `paper-window.zip`, and `SHA256SUMS`).

### Standard Firefox

1. Download `paper-window-0.1.2.xpi` or `paper-window-0.1.2.zip`.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and select the downloaded archive.
4. Click the Paper Window toolbar icon on an interrupted public page.

### Firefox Developer Edition and Nightly

1. Open `about:config` and set `xpinstall.signatures.required` to `false`.
2. Open `about:addons`, click the gear icon, and choose **Install Add-on From File…**.
3. Select `paper-window-0.1.2.xpi`.

## Checksums

```bash
shasum -a 256 -c SHA256SUMS
```

Expected digest for `0.1.2`:

```text
b72bf4fb2cb22733d1e60b45039a06a61eaf9b37d0202d7d98ec878c76a3fd27
```

## Build from source

```bash
git clone https://github.com/SloppyBobbert/Paper-Window.git
cd Paper-Window
npm ci
npm run release
```

Load `dist/manifest.json` or `web-ext-artifacts/paper-window.zip` in `about:debugging#/runtime/this-firefox`.
