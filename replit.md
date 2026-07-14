# Quickk Ads Media — Static Site

## Overview
This project is a static HTML site for **Quickk Ads** (Quickk Ads Media) — an
advertising and media company based in Rajamahendravaram, Andhra Pradesh,
offering Outdoor Advertising, Digital Marketing, Website Development, and AI
Solutions. It began life as a static export of a UK web design agency's
marketing site ("MadeByShape") and was rebranded in place: content, media,
and identity were swapped while the original layout, spacing, animations,
and responsive behavior were deliberately preserved (content/asset swap
only, no redesign). There is no backend, CMS, or build system in this repo.

## Structure
- `index.html` — the single page of the site
- `styles/` — compiled CSS
- `scripts/` — compiled/vendored JS (app bundle, GTM, video player)
- `images/` — images and self-hosted fonts, plus `quickk-logo-black.png`
  (light mode) / `quickk-logo-white.png` (dark mode)
- `videos/quickk-hero-video.mp4` — hero background video (H.264, converted
  from the client-supplied `.mov` via ffmpeg for browser compatibility)

Asset references inside `index.html`/CSS use relative paths (`./images/...`,
`./scripts/...`), so the site works when served from any static file server.
A few absolute `/dist/...` references (favicons, font preloads) and some
dead `madebyshape.co.uk` links/hrefs point to paths that don't exist in this
export — pre-existing, cosmetic only, they don't affect page rendering.

## Running it
A `Static Server` workflow runs `python3 -m http.server 5000` from the
project root and serves `index.html` on port 5000. No install/build step is
required — just start the workflow.

## Notes
- External requests to Vimeo, a CDN (`servd-made-byshape.b-cdn.net`), and
  Google Tag Manager will show 401/blocked errors in this dev environment
  since they expect the original production domain; this doesn't affect the
  static page itself.
- Removed sections (per rebrand instructions, no redesign): "Our Work"
  gallery, the founder/"Hear from Andy" widgets, the video/testimonial
  section after Services, and the Blog/Latest Articles/Insights/AI-review
  block through to the footer.
- The nav bar's mega-menu dropdown links (e.g. "Meet the Team," "Blog,"
  "Shopify" under Services) were intentionally left as-is — the rebrand
  brief said to keep the navbar unchanged aside from the logo swap.
- Footer social icons (LinkedIn/Twitter/GitHub/Instagram/Behance) still
  point to placeholder/old hrefs; the brief asked for Instagram, Facebook,
  LinkedIn, and WhatsApp but no real URLs were supplied yet.

## User preferences
- Rebrand work must be a content/asset swap only — never redesign layout,
  spacing, typography scale, animations, or responsive behavior.
