# Paper Window

A Firefox extension for logged-out visitors interrupted by signup modals on public pages across Pinterest, Instagram, Reddit, TikTok, and news articles.

https://github.com/user-attachments/assets/fded5891-6214-46ca-8d01-12592b07f9a1

*Recorded in an automated Firefox 161.0 profile on Instagram, Pinterest, and Reddit.*

When you click the toolbar button:

1. If a signup modal exposes a dismiss, skip, close, or guest control (including Instagram's icon-only close button), Paper Window clicks it and keeps you on the page.
2. Otherwise, it reads only visibly rendered DOM content and opens a one-use extension tab (`viewer.html`) without modifying the source tab.
3. If sign-in, age verification, or a subscription wall blocks the content, it stops with a Sign-in required view and a link back to the page.

## Pages

- [Download v0.1.1 (.xpi / .zip)](https://github.com/SloppyBobbert/Paper-Window/releases/latest)
- [Installation](Installation)
- [Supported Sites](Supported-Sites)
- [How It Works](How-It-Works)
- [Privacy and Security](Privacy-and-Security)
- [Development and Testing](Development-and-Testing)
