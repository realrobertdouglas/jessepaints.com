# jessepaints.com

A one page static site, served by GitHub Pages from the `main` branch at https://jessepaints.com.

- `index.html` holds the words, the look and the gallery.
- `art/` holds the paintings, the studies and the portrait.
- `CNAME` tells GitHub Pages the custom domain. Leave it in place.

## Add a painting

1. Put the photo in `art/`.
2. In `index.html`, copy one `<figure>` in the gallery and point its `src` and `data-full` at the new file.
3. Write the `alt` text and the caption.
4. Commit and push. The site updates in about a minute.

## DNS

The domain is registered at Spaceship and its DNS is at Cloudflare.
The apex has four `A` records to GitHub Pages and `www` is a `CNAME` to `realrobertdouglas.github.io`.
