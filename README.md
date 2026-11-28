# Sensos homepage redesign (concept)

A single-page concept for the sensos.io homepage: new information architecture, navigation, copy and motion.

**This is an unofficial design concept, not a Sensos production site.** Brand assets, product images and the hero video are loaded from sensos.io; customer logos and quotes are taken from the current sensos.io homepage.

## View it

Open `index.html` in a browser (an internet connection is needed for fonts and the sensos.io assets), or serve the folder:

```bash
python3 -m http.server 4173
```

Then go to http://localhost:4173.

## What's in the page

- **Navigation**: Product, Solutions (by problem and by industry), Customers, Resources, Pricing. The nav, mobile menu and footer use the same names and order.
- **Hero**: video background, with a live shipment card that cycles through three LIA incidents (temperature anomaly, delivery details mismatch, route optimization).
- **Sections**: the problem and use cases → a product tour (Labels / Sync / LIA) plus LIA Labs → a comparison with conventional trackers → results and customer quotes → enterprise integrations → closing CTA.
- **Motion**: scroll reveals, an auto-advancing stepper, a flow diagram and count-up figures. All motion stops when `prefers-reduced-motion` is set.

## Before launch

- Confirm the claims: "Accepted by carriers" and "Works without hubs or scanners".
- Add the source for the $1.5T cost figures, and a named case study behind each "up to" result.
- Add certifications, country coverage and integration logos to the Enterprise section.
- Confirm the company attribution for the two Bayer quotes.
- Replace the `#` links with real pages: 6 product, 8 solutions, Customers, Pricing, Book a demo, and the resources and company pages.
