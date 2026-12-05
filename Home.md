# Paper Window

A Firefox extension for logged-out visitors interrupted by signup modals on public pages across Pinterest, Instagram, Reddit, TikTok, X, and news articles.

https://github.com/user-attachments/assets/4144ad89-050f-46cc-9904-145c704e012c

When you click the Paper Window toolbar button:

1. If an active modal exposes a close, skip, not-now, or guest control, Paper Window clicks it in place and leaves you on the page.
2. Otherwise, it extracts only visibly rendered DOM content and opens an isolated, one-use extension tab (`viewer.html`) without mutating the original page.
3. If sign-in, age verification, or a subscription paywall blocks the content, it stops cleanly at **Sign-in required** with a link back to the page.

## Documentation

| Page | Summary |
| :--- | :--- |
| [Installation](Installation) | Install `v0.1.2` in Standard Firefox, Developer Edition, or Nightly, verify `SHA256SUMS`, or load from source |
| [How It Works](How-It-Works) | Architecture diagram, 10-step DOM extractor, `GuestView` schema, visibility rules, image copy, and viewer lifecycle |
| [Supported Sites](Supported-Sites) | Verified site matrix across Pinterest, Instagram, Reddit, TikTok, X, and news articles plus honest limitations |
| [Privacy and Security](Privacy-and-Security) | Manifest permissions, strict Extension CSP directives, URL sanitization, CORS isolation, and one-use storage |
| [Development and Testing](Development-and-Testing) | Source build workflow, `web-ext run` live reload, `geckodriver` setup, all 6 regression suites, and CI |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Answers for `Sign-in required`, missing CORS media, tab reload behavior, temporary add-on lifetimes, and test setup |

[Download v0.1.2 (.xpi / .zip)](https://github.com/SloppyBobbert/Paper-Window/releases/latest)
