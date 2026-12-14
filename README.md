# narvi.dev

The source of the [narvi.dev](https://narvi.dev) landing page: one static page, no framework and no
build step, served by GitHub Pages straight from the root of this repository.

The code of Narvi itself lives in [narvidev/narvi](https://github.com/narvidev/narvi), under the
Elastic License 2.0.

The logo, favicons, web app manifest and social preview image are copies of the brand kit in
`docs/design/brand/` of narvidev/narvi; the commit they were copied from is named in the section
below, and is updated whenever the copies are.

## Files

| Path | What it is |
|---|---|
| `index.html`, `styles.css` | The page and its one stylesheet. Light and dark follow `prefers-color-scheme`; the motion stops under `prefers-reduced-motion`. No JavaScript, no web font, no request to any third party. |
| `404.html` | The page GitHub Pages serves for an unknown path. |
| `assets/narvi-logo-horizontal-transparent-{light,dark}.svg` | The horizontal logo, for a light and a dark surface. |
| `assets/narvi-github-social-preview.png` | The image link previews show (Open Graph). |
| `favicon.svg`, `favicon-{16x16,32x32,48x48}.png`, `apple-touch-icon.png`, `android-chrome-{192x192,512x512}.png`, `site.webmanifest` | Favicons and the web app manifest, at the root because the manifest's icon paths are root-relative. |
| `CNAME`, `.nojekyll`, `robots.txt` | The custom domain for GitHub Pages, its default site generator turned off, and crawling allowed. |

## Where the brand files come from

Copied byte for byte from `docs/design/brand/` (kit `final-exact-v3`) of narvidev/narvi at commit
[`ee95598b70756de36471fb8ebc388b3afb7414a7`](https://github.com/narvidev/narvi/tree/ee95598b70756de36471fb8ebc388b3afb7414a7/docs/design/brand).
The page's colors are the web UI's, from `web/src/styles/tokens.css` at the same commit.

The arch and spark drawn in the page's hero are the mark's own geometry, from
`svg/mark/narvi-mark-transparent-dark.svg` at the same commit.

## Previewing locally

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. The page uses root-relative paths, so serve the repository root.
