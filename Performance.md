# Performance & quality

Goals: **same brand design**, low weight, calm professional UI, readable layout.

## Media weight (measured 2026-08)

| Stage | Approx. total media |
|-------|---------------------|
| Before optimization | **~44.6 MB** (hero alone ~10 MB) |
| After optimization | **~3.2 MB** (~**93%** smaller) |

HTML document fetch times vary by network; the dominant win is **image bytes**, not HTML alone.

## What we do

1. Compress/resize with repo script `scripts/optimize_images.py` (Python + Pillow).
2. Cache-bust changed assets (`?v=` query).
3. Limit Google Fonts to **Inter** + **Space Grotesk** (used weights only).
4. Async non-critical CSS (e.g. Font Awesome); preload hero when useful.
5. Lazy-load below-the-fold images; keep favicon small.

## What we deliberately avoid

For a professional B2B brochure site:

- Scroll animation libraries (AOS)
- Full-page loading spinners that delay content
- Floating decorative layers / parallax gimmicks
- Typewriter headlines
- Infinite logo marquees and number count-up animations

Soft CSS hover only is enough.

## Readability & alignment (v1.14–v1.15)

| Practice | Site approach |
|----------|----------------|
| Base size | ~16px root |
| Line height | ~1.5–1.65 body |
| Measure | Long text ~65ch max |
| Page shell | ~72rem max width, fluid side gutters |
| Sections | Shared vertical spacing tokens |
| Body copy | Left-aligned in cards and about |
| Headings | Fluid `clamp()` sizes; short headers may center |
| Forms | Comfortable touch targets; 16px inputs on mobile |

Base CSS and the readability layer share the same design tokens so rules do not fight each other.

## Verify after a deploy

1. Footer site version updated  
2. Hard-refresh the homepage  
3. Spot-check hero weight and a service/product image  

See also [[Operations Handbook]] and [[Deployment]].
