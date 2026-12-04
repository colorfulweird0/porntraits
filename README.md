# porntraits.com

The porntraits.com website, moved off Carrd so it lives here and is fully owned by Colorful Weird0.
It is a plain static site (HTML/CSS/JS, nothing to install or build), hosted free on GitHub Pages.

- **Preview:** https://colorfulweird0.github.io/porntraits/
- **Live domain:** https://porntraits.com (after the DNS switch below)

## What's in here
- `index.html` — the whole site: page text, layout, styles and scripts, exactly as published on Carrd.
- `assets/` — images (and videos) the page uses.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

## Changes from the Carrd version
- Contact / sign-up forms now email each submission to **porntraits.com@gmail.com** through FormSubmit (free, no account).
  The first submission sends a one-time activation email to that inbox; click the link in it once.
- Email links point straight to porntraits.com@gmail.com (Carrd used Cloudflare to hide them).

## Still to do
The 30 Shop Gallery pictures and the social share image (card.jpg) still need to be added to assets/images/ (see MISSING_FILES.txt).

## Going live on porntraits.com
1. Repo **Settings → Pages**: Source "Deploy from a branch", branch `main`, folder `/ (root)`, Save.
2. Check the preview link above.
3. In the same Pages settings, enter `porntraits.com` as the **Custom domain** and Save.
4. At your domain registrar, replace the Carrd DNS records with:
   - `A` records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - `CNAME` record for `www`: colorfulweird0.github.io
5. Once GitHub shows the domain as verified (minutes to a few hours), tick **Enforce HTTPS**.
6. Only then cancel / unpublish the Carrd site.
