# carlabee.com

Personal site for Carla Bee (CMB Enterprise Group LLC): resume tools, resume reviews, and local insurance and notary services. Hosted on GitHub Pages at www.carlabee.com.

## Pages
- `index.html` — homepage (shop, free download, resume review, story, services)
- `send-resume.html` — where Stripe sends Resume Review buyers after payment
- `kit-download.html` — where Stripe sends Resume Kit buyers after payment
- `refund-policy.html`, `privacy.html`, `terms.html` — legal pages
- `ai-reel-studio.html` — AI Reel Studio app page
- `*-sample.html`, `*-popup*.html` — earlier website concept designs (not linked from the homepage)
- `styles.css` — shared styles

## Before going live
1. Replace `https://buy.stripe.com/REPLACE_WITH_KIT_LINK` and `REPLACE_WITH_REVIEW_LINK` in `index.html` with real Stripe Payment Links.
2. In Stripe, set each link's after-payment redirect: Kit → `/kit-download.html`, Review → `/send-resume.html`.
3. Add the kit PDF at `files/Translate-Your-Old-Job-Resume-Kit.pdf`.
4. Add a photo at `images/carla.jpg` (square works best).
5. Formspree file uploads need a paid Formspree plan; without it, buyers can email their resume.
