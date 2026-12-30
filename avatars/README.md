# Avatars

Cartoonised portraits for GitHub and social profiles, generated from the same
source photo as the site's hero image.

| File | Backdrop | Notes |
|---|---|---|
| `slate.png` | `#1D262E` | Recommended. Dark ground makes the skin tones carry at small sizes. |
| `warm.png` | `#E9DDD0` | Softer, lighter. Good on dark-themed profiles. |
| `copper.png` | `#A94F0C` | Matches the site accent, but the orange sits close to the skin tones. |

All 600×600 PNG, ~51KB — within every platform's limits (GitHub caps avatars at 1MB).

Pipeline: crop to head-and-shoulders, box-blur to flatten, posterise to 8 levels
per channel, Sobel edge detection for the outlines, then flood-fill the wall from
the border and replace it with a flat colour.
