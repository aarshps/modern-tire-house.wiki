# Performance & quality

Goals: same brand look, low weight, calm professional UI, readable layout. Hosted on **Vercel** (auto HTTPS).

## Media weight (2026 optimization)

| Stage | Approx. total media |
|-------|---------------------|
| Before | ~44.6 MB |
| After | ~3.2 MB (~93% smaller) |

Use `scripts/optimize_images.py` before committing large photos.

## Practices

1. Progressive JPEGs at display size; cache-bust `?v=`.  
2. Fonts: Inter + Space Grotesk only.  
3. Lazy-load below-the-fold images; small favicon.  
4. Async non-critical CSS where helpful.

## Professional UI (do not reintroduce)

- AOS / scroll libraries  
- Full-page loading spinners  
- Floating decorative layers / parallax  
- Typewriter headlines  
- Infinite marquees / number count-ups  

## Readability

| Practice | Approach |
|----------|----------|
| Base size | ~16px |
| Line height | ~1.5–1.65 |
| Measure | Long text ~65ch |
| Shell | ~72rem + fluid gutters |
| Body copy | Left-aligned in cards/about |
| Forms | Comfortable touch targets; 16px inputs |

## Verify after deploy

Footer version, hard-refresh, hero/service images, HTTPS on apex domain.

See [[Operations Handbook]] and [[Deployment]].
