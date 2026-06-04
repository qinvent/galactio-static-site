# galactio.com — static site

A static mirror of the Galactio marketing website (Singapore + Malaysia region
sites), served from **GitHub Pages**. The site is a faithful snapshot of the
original server-rendered PHP site, flattened into plain static files.

## Layout

```
pages/                     # the published site (GitHub Pages serves this directory)
├── index.html             # Singapore homepage
├── about.html, business.html, contests.html, faq.html, contact.html
├── mobileapp_features_c1_p1.html   # mobile app features
├── mobileapp_features_c2_p3.html   # car navigation features
├── mobile-app_download_c1_p2.html  # mobile app download
├── assets/ css/ js/ images/        # Singapore static assets
├── webs/img/                       # Singapore content images
├── webs2/img/                      # Malaysia content images
├── malaysia/              # Malaysia region site (index.html, about.html, ...)
├── CNAME                  # custom domain (galactio.com)
└── .nojekyll              # serve files as-is (no Jekyll processing)
.github/workflows/publish.yml       # deploys ./pages to GitHub Pages
```

## How it was built

- Mirrored both region sites and flattened to root: Singapore at `/`, Malaysia
  at `/malaysia/`.
- `.php` pages converted to `.html`; query-string product pages flattened into
  the filename (e.g. `mobileapp_features.php?catid=1&productid=1` →
  `mobileapp_features_c1_p1.html`).
- All internal `href`/`src`/`url()` links rewritten to root-relative paths so
  they resolve at the site root. External links (App Store, Google Play, social,
  `nav.galactio.com` login) are preserved.

## Deployment

Pushing to `main` triggers `.github/workflows/publish.yml`, which uploads the
`pages/` directory and deploys it to GitHub Pages. No build step — the content
is already static.

### Custom domain

`pages/CNAME` declares `galactio.com`. For the domain to resolve to GitHub Pages,
point DNS at GitHub:

- **Apex `galactio.com`** → A records `185.199.108.153`, `185.199.109.153`,
  `185.199.110.153`, `185.199.111.153` (and AAAA `2606:50c0:8000–8003::153`).
- **`www.galactio.com`** → CNAME to `<org>.github.io`.

Until DNS is cut over, the live `galactio.com` continues to serve from its
current host.

## Known limitations (faithful to the original)

- The **contact form** posts to a PHP backend that does not exist on static
  hosting — it renders but submissions will not work.
- A few image references in `custom.css` / owl-carousel and `favicon.ico` 404 —
  these were already broken on the original site, not conversion regressions.
