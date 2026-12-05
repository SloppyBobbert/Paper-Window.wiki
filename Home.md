# Paper Window

**Paper Window** is a minimal Firefox extension for logged-out visitors interrupted by promotional signup prompts on public pages across Pinterest, Instagram, Reddit, TikTok, and news articles.

https://github.com/user-attachments/assets/fded5891-6214-46ca-8d01-12592b07f9a1

*Recorded in desktop Firefox 161.0 across Instagram, Pinterest, and Reddit.*

## One-click flow

1. **Dismisses optional prompts first** — if a signup modal offers a normal dismiss, skip, close, or guest control (including icon-only close buttons like Instagram's `X`), Paper Window clicks it and keeps you on the original page.
2. **Opens Guest View for already-rendered public content** — when no guest control exists, Paper Window extracts only visibly rendered DOM content into an isolated, one-use extension tab (`viewer.html`) with warm paper light mode and charcoal dark mode. The source tab is left untouched.
3. **Stops honestly at real gates** — if sign-in, age verification, or a subscription paywall blocks the content itself, Paper Window shows **Sign-in required** (or **Guest View unavailable**) with a direct link back to the page instead of bypassing authentication.

## Quick links

- **[Download v0.1.0 (.xpi / .zip)](https://github.com/SloppyBobbert/Paper-Window/releases/latest)**
- **[Installation Guide](Installation)**
- **[Supported Sites & Limitations](Supported-Sites)**
- **[How It Works](How-It-Works)**
- **[Privacy and Security](Privacy-and-Security)**
- **[Development and Testing](Development-and-Testing)**
