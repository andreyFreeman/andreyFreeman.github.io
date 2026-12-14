# andreyfreeman.github.io

Developer website for apps by Andrei Kladov — served by GitHub Pages at https://andreyfreeman.github.io/

| Page | URL | Used for |
|---|---|---|
| Home | `/` | Developer page, list of apps, contact |
| Support | `/support/` | App Store **Support URL** (all apps) |
| Privacy Policy | `/privacy/` | App Store **Privacy Policy URL** (all apps) |
| Terms of Use | `/terms/` | Linked from apps/listings; apps use Apple's Standard EULA |
| Makepaint | `/makepaint/` | App Store **Marketing URL** for Makepaint: a landing page with its own stylesheet (`makepaint/landing.css`), images in `makepaint/img/`; the comparison table's facts are dated in its footnote |
| Telemetry | `/telemetry/` | App Store **Marketing URL** for Telemetry |

Plain HTML + one stylesheet (`assets/style.css`), no build step. `sitemap.xml` lists every page: add new ones there.

## Adding an app
1. Copy `telemetry/` to `<app>/`, update the text and `icon.png`.
2. Add an app card to `index.html`.
3. Add the app to "Apps covered" in `privacy/index.html` (and an app-specific section if it handles any data).
4. Mention it in `terms/index.html` and add FAQ entries to `support/index.html` if useful.
