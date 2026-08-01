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
| **Before** | 842 / 431 / 342 | ~130 KB (`v1.11` page) |
| **After** | *(filled after deploy)* | ~130 KB class (`v1.12`) |

Full page feel is dominated by images + third-party CSS/JS. Cutting media ~45→3 MB is the primary win; HTML timing alone understates the gain for real users.

### Optimizations applied (v1.12)

1. Batch image compression via `scripts/optimize_images.py` (Pillow).
2. Removed unused **Playfair Display** font family; limited Inter / Space Grotesk weights.
3. `preconnect` + hero `preload`; async Font Awesome & AOS CSS.
4. `loading="lazy"` / `decoding="async"` on below-fold images.
5. Deferred AOS; shorter loading overlay (400ms).
6. Shrunk `favicon.ico` (~200 KB → under 1 KB).
7. Cache-bust query `?v=2.0` on assets.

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
