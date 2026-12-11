# korpas11.github.io

Source for <https://korpas11.github.io/>.

- `web/`: the Hugo site.
  - `web/content/`: one Markdown file per menu item or pop-up panel.
  - `web/hugo.toml`: site title, tagline, background and social links.
  - `web/themes/dimension/`: the theme, a port of HTML5 UP's Dimension
    (see its README).
- `.github/workflows/hugo.yml`: builds `web/` and deploys it to GitHub Pages on every
  push to `main`.

## Working on the site

```sh
cd web
hugo server     # preview at http://localhost:1313/
hugo build      # output in web/public/ (not committed)
```
