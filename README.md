# Lenny Pribadi — Portfolio v2

A minimal, responsive Jekyll portfolio for GitHub Pages.

## Pages
- `/` — Home and selected work
- `/web/` — Web development gallery (15 archived website projects)
- `/ios/` — iOS/macOS app projects
- `/about/` — Experience, education, publication, skills, and contact

The header and footer are shared through `_includes/` and `_layouts/default.html`; they are not duplicated across page files.

## Run locally
Requires Ruby, Bundler, and Jekyll. From this folder:

```sh
bundle exec jekyll serve
```

If you do not have a Gemfile yet, install Jekyll and run `jekyll serve`. The site uses standard Jekyll front matter and root-relative paths for the `orenzlover.github.io` project site.

## Replace screenshots
See `ASSET-REPLACEMENT-GUIDE.md`. Web screenshots extracted from your Portfolio List PDF are already included under `assets/web/`. iOS assets are clearly marked SVG placeholders and should be replaced with your actual app screenshots.

## Before publishing
- Replace all iOS placeholder SVGs with screenshots you have permission to publish.
- Add your updated CV as `documents/CV.pdf` if you want to offer a download; the old CV was intentionally excluded.
- Review company/client screenshots and project descriptions for public-sharing permission.
- Confirm that contact details and external links are current.
- Preview on desktop and mobile.

## Notes
- No GitHub profile link is included in the portfolio UI.
- WooKoo and GetBeta link to their App Store listings.
- ChibiCure is labeled as an independent project and is not presented as publicly released.
- OrenjiBudget is labeled as in development.
- Team projects describe your contribution separately from team technologies.
