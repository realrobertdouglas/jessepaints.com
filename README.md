# jessepaints.com

A one page static site, served by GitHub Pages from the `main` branch at https://jessepaints.com.

- `index.html` holds the words and the gallery.
- `styles.css` holds the look.
- `CNAME` tells GitHub Pages the custom domain. Leave it in place.

## Hang a real painting

1. Put the photo in an `images/` folder.
2. In `index.html`, swap a tile's `<div class="piece p1"></div>` for
   `<img src="images/your-file.jpg" alt="Describe the painting">`.
3. Fill in the title and the medium or size in the caption under it.
4. Commit and push. The site updates in about a minute.

## DNS

The domain is registered at Spaceship and its DNS is at Cloudflare.
The apex has four `A` records to GitHub Pages and `www` is a `CNAME` to `realrobertdouglas.github.io`.
