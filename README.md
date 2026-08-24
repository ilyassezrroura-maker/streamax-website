# STREAMAX — IPTV Streaming Landing Page

A static marketing website for STREAMAX, a premium IPTV/TV streaming subscription service targeting the UK market.

## Pages

- `index.html` — Landing page (hero, features, content categories, pricing, devices, how it works, why choose us, FAQ, final CTA, footer)
- `terms.html` — Terms & Conditions (England & Wales)
- `privacy.html` — Privacy Policy (UK GDPR / Data Protection Act 2018)
- `refund.html` — Refund Policy (Consumer Contracts Regulations 2013)
- `styles.css` — Shared stylesheet (design tokens, layout, components)

## Before going live

This is a design/copy template — replace every bracketed placeholder before publishing:

- Pricing (`£XX`) on the Plans section
- Device-connection counts (`[X]`) on each plan
- Company legal name, company number, registered office address and VAT number (footer + legal pages)
- Support email / contact details (footer, FAQ, legal pages)
- Channel list, delivery timeframe, refund window and payment methods (FAQ + Refund Policy)
- Have the legal pages reviewed by a qualified UK solicitor before publishing — they're a structural starting point, not legal advice.

## Running locally

No build step — it's plain HTML/CSS. Open `index.html` directly in a browser, or serve the folder with any static server, e.g.:

```
npx serve .
```
