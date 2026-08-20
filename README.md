# Florida Property Tax Resource Center

An interactive tool showing Amendment 3's projected impact on local property tax
collections across all 67 Florida counties, 760 cities and towns, and 972 ZIP codes.

A Florida TaxWatch initiative. Florida TaxWatch does not support or oppose ballot
measures; this content is for informational purposes.

---

## What's in here

```
index.html                      the whole application
data/fltax.json                 tax + Amendment 3 estimate data (all counties)
data/fl-counties-topo.json      county boundaries (TopoJSON)
js/d3.v7.min.js                 D3 v7.9.0 (bundled, not from a CDN)
js/topojson-client.min.js       topojson-client v3.1.0 (bundled)
fonts/*.woff2                   Archivo + serif faces (bundled, not from Google)
img/logo.png                    Florida TaxWatch logo
```

Everything is self-hosted. The page makes **no external requests** — no CDN, no
Google Fonts, no analytics. It works offline and won't break if a third party
changes or removes a file.

## Deploying with GitHub Pages

1. Push this repository to `github.com/FloridaTaxWatch/Amendment3`.
2. In the repo, go to **Settings → Pages**.
3. Under "Build and deployment", set **Source** to `Deploy from a branch`,
   **Branch** to `main`, folder `/ (root)`. Save.
4. Wait about a minute. The site will be live at:

   ```
   https://floridataxwatch.github.io/Amendment3/
   ```

No build step, no dependencies to install, nothing to configure. It's static files.

### Optional: custom subdomain

If you'd rather serve it from something like `propertytax.floridataxwatch.org`,
add a `CNAME` file at the repo root containing just that hostname, then create a
matching CNAME DNS record pointing at `floridataxwatch.github.io`. Settings →
Pages will then show a "Custom domain" field to confirm it.

## Embedding it in WordPress

Use `embed-snippet.html` in this repo — paste it into an Elementor HTML widget on
the page where the tool should appear.

The snippet renders a responsive `<iframe>` that **resizes itself automatically**
to match the content height. This matters: cross-origin iframes hide their content
height from the parent page for security reasons, so without this you get either a
fixed-height box with an ugly internal scrollbar, or a large empty gap below the
content. `index.html` posts its height to the parent whenever it changes (map
draws, county selected, table tab switched) and the snippet listens for it.

If you change the GitHub Pages URL, update the `src` in that snippet to match.

## Updating the data

The numbers live in `data/fltax.json`. Replace that file and commit — GitHub Pages
redeploys automatically within a minute or so, and every embed of the tool picks up
the new figures immediately. Nothing on the WordPress side needs to be touched.

## Provenance note

This repository was reconstructed from a single self-contained HTML export in which
every asset was inlined as base64 under a UUID filename. Those were extracted back
into real files and the references rewritten to normal relative paths. Two stale
Subresource Integrity (`integrity="sha384-..."`) attributes were removed from the
script tags during that process — they referenced hashes of the original bundled
files, and a mismatched integrity hash causes browsers to refuse to execute the
script entirely.
