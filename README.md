# Henrynatha Guesthouse

One-page website for Henrynatha Guesthouse, a family-run guesthouse in Beraban, Tanah Lot, Bali. Plain HTML, CSS and JavaScript: no framework, no build step.

This is the `v1` branch: the first version of the site, kept as it was first delivered. The current site lives on `main`.

## Structure

```
index.html     the whole site (styles and script inline)
img/           photos, each in two sizes (-sm = 800 px, full = 1440 to 1600 px)
brand/         logo SVGs, brand/png (high-res PNGs), favicon, brand/index.html (logo, colours, fonts)
_headers       Cloudflare Pages security and cache headers
robots.txt
```

## Cloudflare Pages settings

Workers & Pages > Create > Pages > Connect to Git > pick this repo, then:

| Setting | Value |
|---|---|
| Production branch | `main` |
| Framework preset | None |
| Build command | `exit 0` |
| Build output directory | `/` |

Every push to `main` redeploys the site automatically.

## Editing

1. Text: search for the sentence in `index.html` and change it in place.
2. WhatsApp number: appears in the `wa.me/6281775472290` links and in `const WA` near the end of `index.html`. Replace all of them together.
3. Photos: replace a file in `img/` with one of the same name and similar proportions. Keep both the `-sm` and full-size versions.

## After connecting the custom domain

1. In `index.html`, change `og:image` to the full URL, for example `https://henrynatha.com/img/og-image.jpg`, so WhatsApp and Facebook link previews show the photo.
2. Add `<link rel="canonical" href="https://henrynatha.com/">` in the `<head>`.
3. Add the website to the Google Maps listing (Suggest an edit > Website).
