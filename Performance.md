# Performance

Lightweight static site goals: **same visual design**, minimal bytes, fast first paint.

## Baseline vs optimized (2026-08-01)

Measurements from the operator machine and local asset inventory.

### Total image/asset weight (tracked media)

| Stage | Total size | Notes |
|-------|------------|--------|
| **Before** | **~44.6 MB** | Uncompressed hero ~10.2 MB; many 1.5–2.5 MB JPEGs |
| **After** | **~3.2 MB** | Progressive JPEGs, resized to display sizes (~**92.8%** smaller) |

### HTML document fetch (https://moderntirehouse.com/)

Three consecutive `Invoke-WebRequest` samples (HTML only, not full waterfall):

| Stage | Sample times (ms) | Approx. HTML size |
|-------|-------------------|-------------------|
| **Before** (v1.11) | 842 / 431 / 342 (avg **~538 ms**) | ~130 KB |
| **After** (v1.12, post-deploy) | 511 / 340 / 590 (avg **~480 ms**) | ~132 KB |

### Key media after deploy (live)

| Asset | Size | Fetch time (sample) |
|-------|------|---------------------|
| `images/hero.jpeg?v=2.0` | ~213 KB (was ~10.2 MB) | ~645 ms |
| `images/contact.jpg?v=2.0` | ~169 KB (was ~2.7 MB) | ~407 ms |
| `favicon.ico?v=2.0` | 819 B (was ~200 KB) | ~77 ms |

Full page feel is dominated by images + third-party CSS/JS. Cutting media **~44.6 MB → ~3.2 MB (~93%)** is the primary win; HTML-only timing is a weaker signal and can vary with network.

### Optimizations applied (v1.12)

1. Batch image compression via `scripts/optimize_images.py` (Pillow).
2. Removed unused **Playfair Display** font family; limited Inter / Space Grotesk weights.
3. `preconnect` + hero `preload`; async Font Awesome CSS.
4. `loading="lazy"` / `decoding="async"` on below-fold images.
5. Shrunk `favicon.ico` (~200 KB → under 1 KB).
6. Cache-bust query `?v=2.0` on assets.

### Professional polish (v1.13)

1. **Removed** AOS library (CSS/JS) and all `data-aos` attributes.
2. **Removed** loading splash, scroll-progress bar, floating tire decorations, typewriter hero title.
3. **Removed** marquee brand carousel (static brand row), mouse parallax, card click bounce, stats count-up.
4. Softened hover motion (1–4px lift, no scale pop); section titles no longer all-caps shout.
5. Lean site script: nav, mobile menu, smooth scroll, mailto form, header space check only.

### Readability & alignment standards (v1.14–v1.15)

Aligned with common international web typography / WCAG-oriented layout practice:

| Rule | Implementation |
|------|----------------|
| 16px root | `html { font-size: 100% }` |
| Body leading | `line-height: 1.65` |
| Measure | Long copy max **~65ch**; section headers constrained |
| Content width | Shared shell **72rem** + fluid gutters `clamp(1rem, 4vw, 2rem)` |
| Section rhythm | Vertical padding `clamp(4rem, 8vw, 6rem)` (base CSS + tokens) |
| Multi-line body | **Left-aligned** on cards/about (not center) |
| Type scale | Fluid headings via `clamp()` in base rules |
| Forms | ~44px min input height; 16px input font (no iOS zoom) |
| Contact rows | `align-items: flex-start` for multi-line addresses |
| Grids | `minmax(min(100%, …), 1fr)` for even card columns |

**v1.15:** Base layout no longer fights the readability layer — replaced fixed `1400px` shells and `8rem` section padding with the same design tokens end to end.

Re-apply helper: `python scripts/apply_readability.py`

### How to re-measure

```powershell
1..3 | ForEach-Object {
  $sw = [System.Diagnostics.Stopwatch]::StartNew()
  $r = Invoke-WebRequest -Uri "https://moderntirehouse.com/" -UseBasicParsing
  $sw.Stop()
  "$($sw.ElapsedMilliseconds)ms bytes=$($r.RawContentLength)"
}
python scripts/optimize_images.py   # dry inventory: re-run only if adding photos
```

See also agent skill `optimize-site-performance`.
