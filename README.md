# Hsun-Yu Kuo's website

Plain HTML with no build step. GitHub Pages serves the `gh-pages` branch, and the
"Deploy site" workflow updates that branch on every push to `main`.

| File | What it is |
|---|---|
| `index.html` | Homepage |
| `publications/index.html` | Full publication list |
| `assets/img/prof_pic.jpeg` | Profile photo (a square image works best) |
| `assets/pdf/hsun-yu-kuo-cv.pdf` | CV; replace the file to update it |
| `assets/icons/`, `favicon.ico` | Tab icon in SVG, PNG and ICO |
| `robots.txt`, `sitemap.xml` | For search engines; add new pages to the sitemap |

To preview locally, run `python3 -m http.server 8000` in this folder and open
http://localhost:8000.

The previous al-folio version of the site is kept on the `al-folio-archive` branch.
