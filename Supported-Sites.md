# Supported Sites & Limitations

Behavior verified signed-out in desktop **Firefox 161.0**. Paper Window only inspects content already rendered into the browser DOM and never scrapes private APIs or bypasses login/subscription gates.

| Site | What works signed-out | Limitations |
| :--- | :--- | :--- |
| **Pinterest (Pin)** | Opens Guest View with the full copied photo (`i.pinimg.com`), title, balanced multiline caption, and outbound source/recipe button even under `fullPageSignupModal`. | Only outbound source links actually exposed in the public pin DOM are shown. |
| **Pinterest (Board)** | Opens masonry Guest View with visibly rendered board thumbnails (up to 24 cards), keyboard lightbox (`ArrowLeft` / `ArrowRight` / `Escape`), and any real `/pin/<id>/` links present. | On boards such as [`easy-appetizers-and-snacks-for-holiday-hosting`](https://www.pinterest.com/food/easy-appetizers-and-snacks-for-holiday-hosting/), Pinterest withholds `/pin/<id>/` `href` links server-side from signed-out visitors. Guest View displays the rendered preview thumbnails plus a notice that sign-in on Pinterest is required to open individual pins. |
| **Instagram (Post)** | First click activates Instagram's own `Close` button (`svg[aria-label="Close"]`) so you can browse on Instagram; second click opens the post photo and formatted multiline caption in Guest View. | Comment sections and hidden engagement widgets are excluded. |
| **Instagram (Profile)** | Extracts public profile posts into a uniform `4:5` grid with direct `Open post` links and a keyboard lightbox for enlargeable images. | Only posts already loaded in the DOM are extracted. |
| **Reddit** | Extracts `<shreddit-post>` title, `r/subreddit · u/author` byline, and body text (or the post photo on image-only posts), stripping query parameters (`js_challenge`, tokens, etc.). | Clipped previews show as **Preview**; expand the post on Reddit first and click Paper Window again for full body text. Mature/age-gated walls return **Sign-in required**. |
| **TikTok** | Dismisses optional guest/close modals when present, or opens visible profile title/handle/bio or public video caption details in Guest View. | Server-gated feeds and interactive challenges are not bypassed. |
| **NYT & Articles** | Extracts visible heading, byline, and non-hidden article paragraphs into a reading view. | Paywalls (`#gateway-content`, `[data-paywall]`, *"Subscribe to continue reading"*, *"Sign in to continue reading"*) stop with **Sign-in required**. |
