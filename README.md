# VMS Landing Page

Professional landing page for **Visual Mapping System (VMS)** by Contrast Studio — an automated multi-projector calibration tool.

## What is VMS?

VMS is a camera-based calibration system that automates multi-projector alignment using Gray Code structured light patterns. It generates MPCDI-format output compatible with all major media servers (Resolume, Disguise, Pixera, Notch, TouchDesigner, etc.).

### Key Benefits
- **Fast:** 5–15 minute calibration (vs 2+ hours manual)
- **Affordable:** $299–499 (vs $5K+ enterprise competitors)
- **Brand-agnostic:** Works with any projector from any manufacturer
- **Industry-standard output:** MPCDI export to all major media servers
- **Designed for rental & staging:** Built for SMB integrators, rental companies, and event production in Southeast Asia

## Files

- **`index.html`** — Complete landing page with embedded CSS and minimal vanilla JS
  - Single-file delivery (no dependencies, no frameworks)
  - Dark theme with purple/blue gradient accents
  - Responsive design (mobile-friendly)
  - Sections: Hero, Problem/Solution, Features, Comparison Table, Integrations, Pricing, CTA, Footer
  - ~600 lines (HTML + CSS + JS combined)

- **`README.md`** — This file

## Features

✓ **No frameworks** — Pure HTML, CSS, and vanilla JavaScript
✓ **No external dependencies** — Self-contained, instant load
✓ **Responsive** — Works on mobile, tablet, and desktop
✓ **Dark theme** — Professional, modern, tech-industry appropriate
✓ **Comparison table** — VMS vs Christie Mystique, VIOSO, MadMapper
✓ **Email capture** — Simple early-access request form (mailto link)
✓ **Smooth animations** — Fade-in on scroll, hover effects
✓ **Accessibility** — Semantic HTML, ARIA-friendly
✓ **Fast** — Zero network requests, instant page load

## Sections

### Hero
Bold headline with value proposition and early-access CTA.

### Problem/Solution
Three pain points (manual alignment, expensive tools, brand lock-in) followed by VMS solution highlight.

### Features (6 items)
- Camera-based calibration
- Gray Code structured light
- Brand-agnostic support
- MPCDI export
- Fast (minutes, not hours)
- Media server integration

### Comparison Table
VMS vs competitors on:
- Automated calibration
- Brand support
- MPCDI export
- Price
- Media server integration
- Calibration speed
- Curved surface support

### Integrations
Media servers and platforms: TouchDesigner, Disguise, Resolume, Pixera, Notch, D3.

### Pricing
Early access tiers and messaging.

### Call-to-Action
Email capture form for early-access requests.

### Footer
Links, company info, and legal.

## Design Notes

- **Color Scheme:**
  - Primary: Purple (#7c3aed)
  - Secondary: Cyan (#0ea5e9)
  - Accent: Cyan (#06b6d4), Violet (#8b5cf6)
  - Background: Dark slate (#0f172a)

- **Typography:**
  - System font stack (no external fonts)
  - Responsive font sizing with `clamp()`

- **Animations:**
  - Fade-in on scroll (via Intersection Observer)
  - Smooth hover transitions
  - Staggered card animations on page load

## Usage

1. Open `index.html` in any modern browser
2. Share the file or host on a web server
3. Email capture goes directly to `info@contraststudio.net` via mailto link

### To Customize
- Replace `info@contraststudio.net` with your contact email (search in HTML)
- Update gradient colors in CSS `--primary` and `--secondary` variables
- Add additional features or integrations to the grids
- Modify comparison table rows as needed

## Technical Details

- **HTML:** Semantic markup with proper heading hierarchy
- **CSS:** CSS Grid + Flexbox for layout, custom properties for theming
- **JavaScript:** Vanilla JS (smooth scroll, email form, scroll animations)
- **Performance:** ~50KB uncompressed, instant load on any connection

## Browser Support

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Deployment

To go live:
1. Upload `index.html` to your web hosting
2. Configure DNS for `vms.contraststudio.net` or similar
3. Consider adding Google Analytics or similar for tracking (optional)
4. Set up email handling for early-access requests

## Next Steps

- Beta tester feedback integration
- Video demo embed (YouTube/Vimeo)
- Blog/case studies section
- Webinar or technical documentation links
- Community forum or Discord invite
