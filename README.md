# porntraits.com

The porntraits.com website, moved off Carrd so it lives here and is fully owned by Colorful Weird0.
It is a plain static site (HTML/CSS/JS, nothing to install or build), hosted free on GitHub Pages.

- **Preview:** https://colorfulweird0.github.io/porntraits/
- **Live domain:** https://porntraits.com (after the DNS switch below)

## What's in here
- `index.html` — the whole site (Dec 2026 redesign): text, layout, styles and scripts.
- `assets/logo-*.png`, `assets/favicon.png` — the Porntraits logo in white and champagne gold.
- `assets/fonts/` — the site's fonts (Cormorant Garamond and Jost), hosted here so they always load.
- `assets/gallery/` — Juxtaposition gallery images (photo + painting pairs, shared only with client consent).
- `assets/images/` — images from the old Carrd version, no longer used by the page.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

## How commissions work
Each canvas size on the site opens its own monday.com order form (Porntraits.com Order Form board), which then
redirects the client to that size's Stripe payment link. Add-ons are quoted by email and invoiced separately.
The custom-size form sends no payment and returns the client to porntraits.com to wait for a quote.

## Adding a Juxtaposition pair (only with the client's "Yes" on the order form)
1. Upload the photo and the finished painting to `assets/gallery/`.
2. In `index.html`, find `var GALLERY = [` near the bottom and add a line:
   `{ photo: "assets/gallery/name-photo.jpg", painting: "assets/gallery/name-painting.jpg" },`
3. If the client chose "hide or crop my face", crop the photo before uploading.

## Changing prices or add-ons
Search `index.html` for the price (e.g. `$350`) or the add-on name and edit the text.
If a price changes, also update the Stripe payment link its monday.com form redirects to.

## Going live on porntraits.com
1. Repo **Settings → Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
2. Check the preview link above.
3. In the same Pages settings, enter `porntraits.com` as the **Custom domain** and Save.
4. At your domain registrar, replace the Carrd DNS records with:
   - `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www`: colorfulweird0.github.io
5. Once GitHub shows the domain as verified (minutes to a few hours), tick **Enforce HTTPS**.
6. Only then cancel / unpublish the Carrd site.
