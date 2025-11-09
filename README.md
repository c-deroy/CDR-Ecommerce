# CDR — Single-file Landing / E‑commerce Mockup
A lightweight, responsive HTML/CSS landing page for a small e‑commerce storefront (CDR). Contains hero, categories, product cards, testimonials, newsletter and footer — all in one HTML file with embedded CSS.

## Live preview
Open `cdr.html` in any modern browser (double‑click the file or serve it with a simple static server).

## Features
- Full-page hero with CTA
- Responsive category and product grids (CSS Grid)
- Product cards with images, price and Add to Cart button (UI only)
- Testimonials section
- Newsletter subscription input (UI only)
- Simple fixed header navigation and footer

## Files
- `cdr.html` — main file (HTML + embedded CSS)
- `images/` — local assets referenced (e.g., `images/CD Logo.png`)  
- External images are also used via direct URLs for product/hero placeholders

## Structure (important sections / IDs)
- header (navigation)
- `#hero` — hero section
- `#categories` — category grid
- `#products` — product listings
- testimonials
- newsletter
- `#about`
- footer with `#contact` id

## Dependencies
- None — plain HTML and CSS (no JS frameworks). Uses system fonts; Poppins is referenced in CSS but not loaded via Google Fonts in the file (add if needed).

## Quick edits
- Change logo: replace `images/CD Logo.png`
- Change hero image: update the <img> src in `#hero`
- Add/remove products: duplicate `.product-card` blocks in `#products`
- Colors: edit CSS variables or replace color values (primary blue: `#0072ff`, accent: `#00c6ff`, CTA: `#ffeb3b`)

## Accessibility & improvements
- Add alt text for all images (some already present; ensure descriptive text)
- Convert nav links to skip or landmark navigation for screen readers
- Add form handling (newsletter) with server endpoint or use a third‑party service
- Add keyboard focus styles for interactive elements

## Browser support
Works in modern browsers (Chrome, Edge, Firefox, Safari). For legacy support, consider adding vendor prefixes or a CSS reset.

## Troubleshooting
- Images not showing: check local `images/` path and file names; for external images confirm the URL is accessible.
- Page not responsive: clear caches; ensure no parent container width constraints if embedded.

## License
Free to use and adapt. Add your preferred license file if required.

