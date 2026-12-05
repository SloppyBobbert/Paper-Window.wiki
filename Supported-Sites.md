# Supported Sites

Behavior verified signed-out in desktop Firefox 161.0. Paper Window reads only content already rendered in the DOM and does not scrape private APIs or bypass authentication or paywalls.

| Site | Behavior | Limitations |
| :--- | :--- | :--- |
| Pinterest (pin) | Opens Guest View with the copied image, title, balanced caption, and outbound source button even under `fullPageSignupModal`. | Shows only outbound links already present in the public pin DOM. |
| Pinterest (board) | Opens masonry Guest View with visible board thumbnails (up to 24 cards), keyboard lightbox (`ArrowLeft` / `ArrowRight` / `Escape`), and any real `/pin/<id>/` links present. | On boards such as [`easy-appetizers-and-snacks-for-holiday-hosting`](https://www.pinterest.com/food/easy-appetizers-and-snacks-for-holiday-hosting/), Pinterest withholds `/pin/<id>/` `href` links server-side from signed-out visitors. Guest View displays the rendered preview thumbnails and a notice that sign-in is required on Pinterest to open individual pins. |
| Instagram (post) | First click activates Instagram's `Close` button (`svg[aria-label="Close"]`) to keep you on Instagram; second click opens the post photo and multiline caption in Guest View. | Comment sections and hidden engagement widgets are excluded. |
| Instagram (profile) | Extracts loaded public posts into a uniform 4:5 grid with direct `Open post` links and a keyboard lightbox for enlargeable images. | Extracts only posts already loaded in the DOM. |
| Reddit | Extracts `<shreddit-post>` title, `r/subreddit · u/author` byline, and body text (or the photo on image-only posts) while stripping query params. | Clipped posts open as a Preview; expand on Reddit and click again for the full text. Mature/age gates return Sign-in required. |
| TikTok | Dismisses optional guest/close modals or opens visible profile title/handle/bio or caption text in Guest View. | Server-gated feeds and interactive challenges are not bypassed. |
| NYT & articles | Extracts visible heading, byline, and non-hidden paragraphs into a reading view. | Paywalls (`#gateway-content`, `[data-paywall]`, *"Subscribe to continue reading"*, *"Sign in to continue reading"*) return Sign-in required. |
