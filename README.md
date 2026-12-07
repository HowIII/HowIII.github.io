# howiii.github.io

Source of https://howiii.github.io/, the homepage of Zheyu Zhang.

Plain HTML and CSS with no build step. GitHub Pages serves the repository root.

| File | What it is |
|---|---|
| `index.html` | The whole site: statement, news, research, publications. |
| `style.css` | All styles. Colours, fonts and column widths are the custom properties at the top. |
| `404.html` | Shown for any address that does not exist. |
| `favicon.svg` | Tab icon. |
| `images/` | The portrait, and one figure per thesis paper, 520 px wide, shown beside its entry. |
| `fonts/` | STIX Two Text (Latin subset), under the SIL Open Font License in `fonts/OFL.txt`. |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## Editing

- News: add a `<div>` with a `<dt>` date and a `<dd>` sentence at the top of the `news` list in
  `index.html`, and delete lines that are out of date.
- Paper: add an `<li>` to the matching `pubs` list. Give it an `id` if another part of the page
  links to it.
- Header links: add an `<li>` to the `links` list.
- Portrait: `images/zheyu-zhang.jpg`, 480 x 600 (4:5). To change it, replace the file with one of the same shape.

To preview, open `index.html` in a browser, or run `python3 -m http.server` in this folder and
open http://localhost:8000/.
