# Supported Sites

Behavior verified signed-out in desktop Firefox 161.0. Paper Window reads only content already rendered in the DOM and does not scrape private APIs or bypass authentication or paywalls.

| Site | Behavior | Limitations |
| :--- | :--- | :--- |
| Pinterest (pin) | Opens Guest View with the copied image, title, balanced caption, and outbound source button even under `fullPageSignupModal`. | Shows only outbound links already present in the public pin DOM. |
| Pinterest (board) | Opens masonry Guest View with visible board thumbnails (up to 24 cards), keyboard lightbox (`ArrowLeft` / `ArrowRight` / `Escape`), and any real `/pin/<id>/` links present. | On boards such as `easy-appetizers-and-snacks-for-holiday-hosting`, Pinterest withholds `/pin/<id>/` `href` links server-side from signed-out visitors; Guest View displays preview thumbnails plus a notice. |
| Instagram (post) | First click activates Instagram's `Close` button (`svg[aria-label="Close"]`); second click opens the post photo and multiline caption in Guest View. | Comment sections and hidden engagement widgets are excluded. |
| Instagram (profile) | Extracts loaded public posts into a uniform 4:5 grid with direct `Open post` links and a keyboard lightbox. | Extracts only posts already loaded in the DOM. |
| Reddit | Dismisses `<auth-flow-modal>` shadow-DOM prompts or extracts `<shreddit-post>` title, `r/subreddit · u/author` byline, and body text (or photo) while stripping query params. | Clipped posts open as a Preview; mature/age gates return Sign-in required. |
| TikTok | Dismisses optional guest/close controls on profiles and videos; stops at Sign-in required if TikTok advances to a birthday/age gate; extracts visible captions when readable. | Server-gated feeds and age verification gates are never bypassed. |
| X | Dismisses promotional reply/signup modals (`[data-testid="app-bar-close"]` / `[aria-label="Close"]`) or extracts visible post text (`Post by @handle`) and CORS-readable images. | Cross-origin `pbs.twimg.com` media without CORS headers is omitted. |
| News articles | Extracts visible heading, byline, and non-hidden paragraphs into a reading view (verified on NPR and NYT public previews). | Paywalls (`#gateway-content`, `[data-paywall]`, *"Subscribe to continue reading"*) return Sign-in required. |
