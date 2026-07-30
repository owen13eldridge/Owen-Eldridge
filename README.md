# CEPA Readiness Score

A single-page, client-only tool for wealth advisors to assess how ready a
business-owner client is for a future business exit or sale.

## Running it

No build step, no server, no dependencies to install. Just open `index.html`
in a browser, or host it as a static file (e.g. behind your firm's internal
site, S3/CloudFront, Netlify, etc.).

```
open index.html
```

## How it works

- Everything runs client-side. There is no backend, no database, and no
  network calls except two optional, non-essential ones:
  - Google Fonts (Fraunces + Inter) — falls back to system serif/sans fonts if unreachable.
  - jsPDF (loaded from a CDN, only when "Download PDF" is clicked) — falls back
    to the browser's native print-to-PDF dialog if it can't load (e.g. offline).
- State (business name + answers) lives only in an in-memory JS object. There
  is no `localStorage`, no cookies, and no persistence of any kind. Reloading
  the page clears everything.
- The only optional text field, "Business Name," is never required and is
  used only to help the advisor recognize their own notes — it is not
  validated, stored, or sent anywhere.

## Customizing the branding

All brand values live as CSS custom properties at the top of the `<style>`
block in `index.html`:

```css
:root {
  --color-primary: #0B2545;   /* deep navy */
  --color-accent: #A9843A;    /* muted bronze/gold */
  --color-bg: #FAF8F4;
  --font-header: 'Fraunces', Georgia, serif;
  --font-body: 'Inter', sans-serif;
  ...
}
```

These are placeholder values chosen to match a calm, editorial "fiduciary
wealth management" aesthetic in the spirit of evermay.com. A direct fetch of
evermay.com to confirm exact hex codes and font names returned an HTTP 403
(blocked), so the palette/fonts here were not pulled directly from the site.
To match it exactly:

1. Get the real primary/accent hex codes and font family names from the
   firm's brand guide or by inspecting evermay.com's CSS in a browser
   (DevTools → Elements → computed styles).
2. Update the `:root` variables above.
3. Swap the placeholder logo — it's an inline `<svg class="logo-mark">` in
   the `<header class="app-header">` block near the top of the `<body>`.
   Replace it with an `<img src="your-logo.svg">` or the firm's actual SVG markup.

## Customizing the compliance disclaimer

The disclaimer text (shown on the results screen and included in both the
Export Summary text and the PDF) is a single JS constant near the top of the
`<script>` block:

```js
var DISCLAIMER = '... Please consult your Wealth Advisor, ... [Insert Firm Disclaimer Here]';
```

Replace `[Insert Firm Disclaimer Here]` with the firm's actual compliance
language before using this internally.

## Scoring logic

- Each of the 14 questions is answered on a 1–5 scale.
- Category score = average of its questions' scores, rescaled to 0–100:
  `(avg - 1) / 4 * 100`.
- Overall score = sum of each category's 0–100 score multiplied by its
  weight (Business Value 25%, Personal Financial 25%, Personal & Family 15%,
  Structural & Succession 20%, Risk & Contingency 15% — weights sum to 100%).
- Tiers: 0–40 Early Stage, 41–70 Developing, 71–90 Well Prepared, 91–100 Exit Ready.
- Per-category plain-English notes use the same low (<41) / mid (41–70) /
  high (>70) bands as the tiers.
- The "next recommended step" on the results screen and in the export always
  targets the single lowest-scoring category.

## No PII, no persistence

There are no client name, account number, SSN, or other PII fields anywhere
in the app. The only optional free-text field is a business nickname for the
advisor's own reference, and it is never required or saved.
