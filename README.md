# grok.xyogism.lol

A static single page for the Grok for Builders reviewers. Plain HTML and one CSS file, no trackers, no external fonts or CDNs. Latin Modern fonts are served from `fonts/` (GUST Font License, see `fonts/GUST-FONT-LICENSE.txt`).

- `index.html` semantic markup
- `css/style.css` the house LaTeX-article style (copied from the investor portal build) plus a few additions at the bottom
- `fonts/` Latin Modern woff2

No JavaScript is used. If any is added later it must be a separate `.js` file: the server's CSP blocks inline scripts, and the page's own CSP meta tag allows scripts from `'self'` only.

Draft: devOPA does the final styling pass.
