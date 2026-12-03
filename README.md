# Henrynatha Guesthouse

One-page website for Henrynatha Guesthouse, a family-run guesthouse with four private rooms in Beraban, Tanah Lot, Bali. Plain HTML, CSS and JavaScript: no framework, no build step.

## Structure

```
index.html     the whole site (styles and script inline)
img/           photos (-800/-900 small, -1600 large, -2400 for full-width photos)
               pattern-light.svg and pattern-dark.svg: the rotating Jepun leaf pattern
brand/         logo SVGs, brand/png (high-res PNGs), favicon, brand/index.html (logo, colours, fonts)
_headers       Cloudflare Pages security and cache headers
robots.txt
```

## Page order

Hero, Welcome to our home, Rooms, What our guests say, Quiet fields close to the coast, Around the house, A day at Henrynatha, Plan your stay, Good to know, footer.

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
3. Google Maps link: `https://maps.app.goo.gl/KjHE1NwhJexf2W9T6` appears in the header (Location), Nearby, Find us and the footer.
4. Photos: replace a file in `img/` with one of the same name and similar proportions. Keep every size of that photo.
5. Travel times: the `trips` list in the Nearby section; the bar width (`--p`) is the time as a share of 60 minutes.

## After connecting the custom domain

1. In `index.html`, change `og:image` to the full URL, for example `https://yourdomain.com/img/og-image.jpg`, so WhatsApp and Facebook link previews show the photo.
2. Add `<link rel="canonical" href="https://yourdomain.com/">` in the `<head>`.
3. Add the website to the Google Maps listing (Suggest an edit > Website).
