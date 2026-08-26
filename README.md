# Vaughn Funds Placeholder Site

Minimal static placeholder for https://vaughnfunds.com/.

## GitHub Pages setup

1. Upload all files in this repository to the repository root.
2. In GitHub: Settings → Pages.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**.
5. Save.
6. Set the custom domain to **vaughnfunds.com**.
7. After DNS validation succeeds, enable **Enforce HTTPS**.

## DNS

For an apex domain on GitHub Pages, use GitHub's current documented apex A/AAAA records
at your DNS provider. Configure `www` as GitHub recommends if you want both hostnames.

Do not remove Microsoft 365 MX/TXT/autodiscover records used for email.

## Files

- `index.html` — placeholder home page
- `styles.css` — styling
- `favicon.svg` — browser icon
- `404.html` — custom 404 page
- `robots.txt` — crawler instructions
- `sitemap.xml` — sitemap for search engines
- `CNAME` — GitHub Pages custom domain
- `.nojekyll` — disables Jekyll processing
