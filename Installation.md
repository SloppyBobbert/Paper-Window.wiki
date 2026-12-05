# Installation

Requires desktop Firefox 142 or newer (`strict_min_version: "142.0"` in `public/manifest.json`). Paper Window has no Chrome/Chromium port because it relies on Firefox WebExtension APIs and MV3 `browser.scripting` behavior tested directly against desktop Firefox.

https://github.com/user-attachments/assets/733b473f-3fcb-4d2a-ac67-9cca8e915121

## Download a prebuilt release

Download `paper-window-0.1.2.xpi` or `paper-window-0.1.2.zip` from [Releases (`v0.1.2`)](https://github.com/SloppyBobbert/Paper-Window/releases/latest). Unversioned mirrors (`paper-window.xpi`, `paper-window.zip`, and `SHA256SUMS`) also live inside [`release/`](https://github.com/SloppyBobbert/Paper-Window/tree/main/release) in the repository.

### Standard Firefox (temporary session install)

Mozilla requires AMO signing for permanent installs on standard release channels. To run Paper Window in standard Firefox:

1. Download `paper-window-0.1.2.xpi` or `paper-window-0.1.2.zip`.
2. Open `about:debugging#/runtime/this-firefox` in the address bar.
3. Click **Load Temporary Add-on…** and select the downloaded archive (`.xpi` or `.zip`).
4. Click Firefox's Extensions puzzle button next to the address bar, open the gear menu next to **Paper Window**, and choose **Pin to Toolbar** so the icon stays visible.

> [!NOTE]
> Temporary add-ons unload automatically when you quit Firefox. Re-load the archive on your next session, or use Developer Edition / Nightly for persistent unsigned installs.

### Firefox Developer Edition and Nightly (persistent install)

1. Open `about:config`, accept the caution prompt, search for `xpinstall.signatures.required`, and toggle it to `false`.
2. Open `about:addons` (`Cmd+Shift+A` / `Ctrl+Shift+A`), click the gear menu, and choose **Install Add-on From File…**.
3. Select `paper-window-0.1.2.xpi`. The extension stays installed across Firefox restarts.

## Verify download checksums

Compare downloaded files against `SHA256SUMS` from the release page:

```bash
# macOS / Linux
shasum -a 256 -c SHA256SUMS

# GNU coreutils (Linux)
sha256sum -c SHA256SUMS
```

Expected SHA-256 digest for `v0.1.2`:

```text
b72bf4fb2cb22733d1e60b45039a06a61eaf9b37d0202d7d98ec878c76a3fd27  paper-window-0.1.2.xpi
b72bf4fb2cb22733d1e60b45039a06a61eaf9b37d0202d7d98ec878c76a3fd27  paper-window-0.1.2.zip
```

## Build & run from source

Requires Node.js `^20.19.0 || >=22.12.0`:

```bash
git clone https://github.com/SloppyBobbert/Paper-Window.git
cd Paper-Window
npm ci
npm run release
```

This creates:

- Unpacked build in `dist/` (select `dist/manifest.json` in **Load Temporary Add-on…**)
- Packaged archive in `web-ext-artifacts/paper-window.zip`

For an instant local Firefox session that auto-reloads whenever you rebuild:

```bash
# macOS
npx web-ext run --source-dir dist --firefox /Applications/Firefox.app/Contents/MacOS/firefox

# Linux (if firefox is on PATH)
npx web-ext run --source-dir dist
```
