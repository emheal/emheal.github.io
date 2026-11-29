# emheal.com

Homepage (the RADIOPORT radio player) hosted with GitHub Pages.

## Structure

- `index.html` — the homepage (radio players)
- `styles.css`, `playlist.html`, `shuffle.html` — RADIOPORT pages
- `CNAME` — tells GitHub Pages to use the custom domain `emheal.com`

## Publishing

1. Create a repo on GitHub (e.g. `emheal.github.io`) and push this folder to it.
2. In the repo: **Settings → Pages** → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Under **Custom domain**, enter `emheal.com` and save. Enable **Enforce HTTPS** once it becomes available.

## DNS

Remove any existing records that point `emheal.com` to Squarespace or Behance (A records, CNAMEs, or forwarding rules), then add:

| Type | Name | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |

Optional `www` subdomain:

| Type | Name | Value |
|------|------|-------|
| CNAME | www | YOUR-USERNAME.github.io |

DNS changes can take up to a few hours to propagate.
