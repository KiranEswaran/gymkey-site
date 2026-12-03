# GymKey website

Static HTML/CSS/JavaScript single-product launch site for Devtek Pty Ltd. The opening screen uses the approved transparent, high-resolution GymKey product render, the launch subheadline and a compatibility strip, with the live pack options: one GymKey for A$89 total, or two or more for A$69 each (AUD, incl. GST in Australia; ships to AU, US & Canada). Copy follows Section 6 of `docs/GYMKEY_LAUNCH_COPY_MASTER.md`. The multi-pack quantity selector runs from 2–10 and updates the total. A horizontal four-step section explains setup, tap-in, training and tap-out, with the title and outcome copy above a complete, uncropped screenshot captured from the current iPhone app build.

The customer review section is off for launch (left as an HTML comment in `index.html`): never show sample or placeholder reviews. Restore it only with real, permissioned customer reviews; the carousel styles and script handlers remain. The seven-item FAQ uses native `details` elements and keeps only one answer open at a time. `support.html` and `privacy.html` carry the canonical Devtek copy; replace `[SUPPORT_EMAIL]` (and `[DISPATCH_WINDOW]` in the FAQ) before deploying.

The approved render remains static because a single two-dimensional image cannot produce an honest view of unseen sides. A future 360-degree interaction should use a photorealistic, production-accurate 3D asset or a complete turntable render. Checkout remains unavailable until a server-side Stripe Checkout Session endpoint is connected, so the current page cannot take payment.

## Stripe wiring seam

Set the single `data-checkout-endpoint` value on the `<body>` in `index.html` to an HTTPS endpoint that:

1. accepts `POST { "sku": "gymkey", "quantity": 1 }`;
2. validates quantity server-side as an integer from 1–10;
3. creates a Stripe Checkout Session using a server-held price ID and secret key; and
4. returns `200 { "url": "https://checkout.stripe.com/..." }`.

Never place a Stripe secret key or trusted price amount in this static repository. The endpoint must calculate the price from its own trusted product configuration. Until the data attribute is non-empty, the checkout button stays disabled and the page states that no payment is taken.

## Local preview

```sh
python3 -m http.server 4197 --bind 127.0.0.1 --directory website
```

Open `http://127.0.0.1:4197/`.

## Deployment

This directory is published as the standalone public `gymkey-site` repository. Its local `.github/workflows/pages.yml` workflow deploys the site to GitHub Pages. No build step or paid service is required. Connect and test the server-side Stripe endpoint before enabling checkout.
