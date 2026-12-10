# Michigan Quality Deer Habitat — Website

A single-page static website (`index.html` plus images). There is no build step.

## How the site works

- **Pages:** everything is in `index.html`. Styles are at the top of the file, the page content is in the middle, and a small script is at the bottom.
- **Contact form:** submissions go to [Formspree](https://formspree.io) (form "MQDH Contact"), which emails them to the site owner. No server or password is needed.
- **Hosting:** Netlify.

## Common edits

| What | Where in `index.html` |
| --- | --- |
| Prices | the `PRICING` section; change the number in `<div class="price-amount">` |
| Featured photo ("This Year's Archery Buck") | top of the `GALLERY` section, look for `feature-buck` |
| Gallery photos | `GALLERY` section, each `gallery-item` block |
| Services | `SERVICES` section, one `card` per service |

### Adding photos

Phone photos are huge (5–10 MB). Shrink them before adding so the site stays fast:

```bash
# JPG/PNG: max 1600px on the long side, ~80% quality
convert photo.jpg -auto-orient -resize 1600x1600\> -strip -quality 80 images/new-photo.jpg

# iPhone/Android HEIC photos: convert to JPG first (heic-convert is a dev dependency)
npm install
```

## Preview locally

```bash
npm install
npm start          # http://localhost:3000
```

`server.js` only serves the files for local preview; the live site doesn't use it.
