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
  --color-primary: #46564F;   /* dark slate-sage (evermay "EVER") */
  --color-accent: #B9A47D;    /* warm tan/khaki (evermay "MAY") */
  --color-bg: #FAF8F4;
  --font-header: 'Public Sans', sans-serif;
  --font-body: 'Inter', sans-serif;
  ...
}
```

These values are matched directly to evermay.com's real logotype (a
two-tone wordmark — dark slate-sage "EVER" + warm tan/khaki "MAY" — supplied
directly as a logo image, since a live fetch of evermay.com is blocked) and
to the bold sans-serif headline style used on their marketing site. To
refine further:

1. Confirm exact hex codes against the firm's brand guide if one exists —
   the values above are close estimates sampled from the provided logo
   artwork, not pixel-exact color picks.
2. Update the `:root` variables above.
3. The header wordmark is plain styled text — two `<span>`s
   (`.wm-dark` / `.wm-accent`) inside `.wordmark` in the
   `<header class="app-header">` block near the top of the `<body>`. Swap it
   for `<img src="your-logo.svg">` if the firm provides real logo artwork
   instead of recreating it in CSS.

## Customizing the compliance disclaimer

The disclaimer text (shown on the results screen and included in both the
Export Summary text and the PDF) is a single JS constant near the top of the
`<script>` block:

```js
var DISCLAIMER = '... Please consult your Wealth Advisor, ... [Insert Firm Disclaimer Here]';
```

Replace `[Insert Firm Disclaimer Here]` with the firm's actual compliance
language before using this internally.

## Assessment framework

13 questions across 3 sections, following the CEPA (Certified Exit Planning
Advisor) model:

1. **Financial Readiness** (The Value & Wealth Gap) — 4 questions: owner's
   target sale number, CPA-reviewed financials, 3-year EBITDA trend,
   corporate structure/tax review.
2. **Personal Readiness** (Life After Business) — 4 questions: post-exit
   plan, family/spouse alignment, estate planning documents, net worth
   diversification outside the business.
3. **Business Readiness & Attractiveness** (The Four Capitals) — 5
   questions covering Human Capital (owner dependence), Customer Capital
   (concentration risk), Structural Capital (documented SOPs), Social
   Capital (brand/culture), and Legal & Compliance.

## Scoring logic

- Each question is answered on a 1–5 scale.
- Category score = average of its questions' scores, rescaled to 0–100:
  `(avg - 1) / 4 * 100`.
- Overall score = sum of each category's 0–100 score multiplied by its
  weight (Financial Readiness 30%, Personal Readiness 25%, Business
  Readiness & Attractiveness 45% — weights sum to 100%).
- Tiers: 0–40 Early Stage, 41–70 Developing, 71–90 Well Prepared, 91–100 Exit Ready.
- Per-category plain-English notes use the same low (<41) / mid (41–70) /
  high (>70) bands as the tiers.

## Attractiveness vs. Readiness matrix

The results screen plots two derived axes on a 2x2 grid:

- **X (Business Attractiveness)** = the Business Readiness & Attractiveness
  category score.
- **Y (Owner Readiness)** = the unweighted average of Financial Readiness
  and Personal Readiness category scores.

A score of 50 on each axis is the quadrant midpoint. The four quadrants —
Early Stage, Business Ready/Owner Not, Owner Ready/Business Not, and Exit
Ready — surface the common real-world mismatch where a business could sell
today but the owner isn't personally/financially ready (or vice versa).

## Red flag alerts

A handful of questions are marked as deal-killer indicators in the code
(`critical: true` on the question object): owner dependence, customer
concentration, net worth concentration (>70% in the business), and legal/IP
gaps. Any critical question answered 1 or 2 surfaces as a red, top-of-results
alert regardless of its category's overall score — these are the risks that
most commonly sink a deal or its price, independent of how the rest of the
category scores.

## Prioritized action plan ("Your Next 90 Days")

Every question carries a short `action` sentence. The results screen ranks
all 13 answered questions by raw score (ties broken by question order) and
shows the 3 lowest-scoring ones as a numbered action plan — regardless of
which category they fall in, so the advisor and owner always see the
single highest-leverage next steps first.

## No PII, no persistence

There are no client name, account number, SSN, or other PII fields anywhere
in the app. The only optional free-text field is a business nickname for the
advisor's own reference, and it is never required or saved.
