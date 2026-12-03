# Asset replacement guide

All portfolio images live under `assets/`. Keep the folder structure and filenames where possible so the pages continue to work.

## Web screenshots

The 15 web project screenshots from `Portfolio List.pdf` have been extracted and optimized. Files are in `assets/web/` and are named after each project. Replace a file with an updated screenshot using the same filename to update it without editing HTML.

## iOS and macOS screenshots

The files below are temporary, labeled placeholders — they are not actual product screenshots. Replace each SVG with a screenshot image and update the matching `<img src>` in `ios/index.html` and, for WooKoo / ChibiCure, `index.html`.

- `assets/ios/wookoo-placeholder.svg`
- `assets/ios/getbeta-placeholder.svg`
- `assets/ios/meng-placeholder.svg`
- `assets/ios/chibicure-placeholder.svg`
- `assets/ios/orenjibudget-placeholder.svg`

Recommended: export clean device screenshots as WebP or optimized JPEG/PNG. Use a consistent portrait crop for iPhone apps and a landscape crop for OrenjiBudget. Do not use generated mockups as if they were real app screens.

## Shared images

Use `assets/images/shared/` for any portrait, logo, or general image you decide to add later.

## CV

The previous CV is intentionally not bundled. Add the updated PDF as `documents/CV.pdf` when ready.
