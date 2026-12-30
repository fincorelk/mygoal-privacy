# MY GOAL — Privacy Policy & App Website

Redesigned static site for **https://fincorelk.github.io/mygoal-privacy/**.

## Files
- `index.html` — Complete Liquid Glass page (automatic country-based language detection + searchable 30-language picker + RTL support + Light/Dark theme switcher + SEO/Open Graph metadata + Google API Limited Use disclosure).
- `locales.js` — All 30 official languages extracted directly from `mygoal54/constants/locales/legal/` (`privacy`, `terms`, `disclaimer`, `security`, `licenses`), UI labels, and country/timezone mappings.
- `icon.png` — Official MY GOAL app icon (copied from `mygoal54/assets/images/icon.png`).
- `favicon.png` — Browser favicon (copied from `mygoal54/assets/images/favicon.png`).

## How Language Auto-Detection Works
1. URL parameter `?lang=<code>` (e.g., `?lang=ja`, `?lang=si`, `?lang=ar`)
2. Saved manual choice in browser `localStorage`
3. Instant offline country detection via browser timezone (`Intl.DateTimeFormat`) + `navigator.languages`
4. Anonymous country-code fallback (`https://api.country.is/`, 2.5s timeout, cached per session)

## How to Publish to GitHub Pages
1. Open your GitHub repository: `https://github.com/fincorelk/mygoal-privacy`
2. Click **Add file → Upload files**.
3. Upload **`index.html`**, **`locales.js`**, **`icon.png`**, and **`favicon.png`** to the root of the repository (replacing the old `index.html`).
4. Click **Commit changes**.
5. Wait ~1 minute and refresh **https://fincorelk.github.io/mygoal-privacy/**.

> Tip: All required anchor links (`#privacy`, `#terms`, `#security`, `#disclaimer`, `#licenses`, `#contact`) and the exact `https://www.googleapis.com/auth/drive.appdata` OAuth disclosure are preserved verbatim in the HTML for Google OAuth verification and Play Store compliance.
