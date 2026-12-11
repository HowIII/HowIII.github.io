# howiii.github.io

Source of https://howiii.github.io/, the homepage of Zheyu Zhang.

Plain HTML and CSS with no build step. GitHub Pages serves the repository root.

| File | What it is |
|---|---|
| `index.html` | The whole site: bio, news, research, publications, teaching. |
| `style.css` | All styles. Link colours are the custom properties at the top. |
| `404.html` | Shown for any address that does not exist. |
| `favicon.svg` | Tab icon. |
| `images/` | The portrait, and one figure per thesis paper, 520 px wide, shown beside its entry. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Editing

- News: add an `<li>` with a `<span class="date">` at the top of the `news` list in `index.html`.
- Paper: copy a `<div class="pub">` block (with a figure) or add an `<li>` to the `others` list.
- Header links: add an `<a>` to the `links` line, separated by ` / `.
- Portrait: `images/zheyu-zhang.jpg`, 480 x 600 (4:5), shown cropped to a circle.

To preview, open `index.html` in a browser, or run `python3 -m http.server` in this folder and
open http://localhost:8000/.
