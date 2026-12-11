# Hugo site: design notes

In December 2026 the site moved from a hand-written Markdeep landing page (with the
recipes in `cooking/`, served from the `publish` branch) to Hugo with the HTML5 UP
Dimension template. The recipes moved to their own repository. This file records
how the site is set up and why.

## Decisions

| Topic | Decision |
|---|---|
| Generator | Hugo, standard edition (set up with v0.172.0) |
| Source location | `web/`, so other things can live elsewhere in the repo |
| Template | HTML5 UP [Dimension](https://html5up.net/dimension), made into a Hugo theme |
| Theme location | `web/themes/dimension/`, in this repo for now; it can be moved to its own repo later with `git subtree split` |
| Theme name | `dimension` for now. It's HTML5 UP's name, and Hugo ports with that name may already exist, so pick a new one before publishing the theme. |
| CSS | The template's compiled `main.css`, with minimal changes; the Sass sources are kept for reference but not compiled (compiling them would need Dart Sass) |
| Deployment | GitHub Actions builds `web/` and deploys to Pages on every push to `main` |
| Workflow | Work on a branch, review it, then merge into `main` |
| Recipes | Live in their own repository, published at `/recipes/`; the Recipes panel links there |

## Repository layout

```
.github/workflows/hugo.yml   builds web/ and deploys to GitHub Pages
web/
  hugo.toml                  site title, tagline, background, social links
  content/                   one Markdown file per menu item or pop-up panel
  static/images/bg.jpg       background image
  themes/dimension/          the theme (has its own README.md)
    layouts/                 baseof, home, _partials/, _shortcodes/
    assets/                  CSS and JS (fingerprinted by Hugo), Sass sources
    static/                  webfonts, overlay.png, default bg.jpg
    exampleSite/             recreates the original demo
    LICENSE.txt, theme.toml, README.md
.gitignore                   Hugo build output
README.md                    short overview
```

## How the theme works

- Each top-level page in `content/` is one menu item, ordered by `weight`.
- A page with a body becomes a pop-up panel. Its id is the file name, so
  `about.md` opens at `#about`. Optional front matter: `image`, `imageAlt`.
- A page with `link:` in its front matter becomes a plain menu link instead of a
  panel.
- Site settings in `[params]`: `description` (tagline, Markdown allowed),
  `logoIcon`, `background`, `copyright`, and a `[[params.social]]` list
  (`name`, `icon`, `url`).
- Shortcodes:
  - `{{< button href="..." label="..." icon="solid fa-..." primary="true" >}}`
  - `{{< social >}}`
- `layouts/_partials/head-extra.html` is empty; override it in the site for
  favicons, analytics and so on.
- The footer keeps the "Design: HTML5 UP" credit, which the CC BY 3.0 license
  requires.

The theme's own `README.md` has the full details.

## Things to know

- **`link`, not `url`:** Hugo already uses the `url` front matter key for a page's
  own address.
- **Settings the theme can't set:** Hugo ignores `disableKinds` and `cascade` in a
  theme's config, so they're in `web/hugo.toml`. They keep the panel pages from
  being rendered as pages of their own and turn off tags, RSS and the sitemap.
  Anyone else using the theme needs to copy them (see the theme README).
- **Link hrefs are used exactly as written.** If `relURL` were applied, Hugo would
  prefix links like `/recipes/` with the site's path whenever the site moved to a
  sub-path, which would break links to other repos on the same host. Image paths do
  go through `relURL`.
- **Changes to the template's `main.css`:** these are the only changes to the
  template's own files.
  - Image paths are `../images/` instead of `../../images/` (also in the matching
    Sass files), because the CSS is served from `/css/`.
  - The `@import url(fontawesome-all.min.css);` line is removed. Hugo only publishes
    assets a template asks for, so that import got a 404 and no icons showed.
    `head.html` loads `fontawesome-all.min.css` as its own fingerprinted stylesheet
    instead. `assets/sass/main.scss` still has the import; drop it if the Sass is
    ever compiled.
- **Deprecations in Hugo 0.158+:** `languageCode` is now `locale`, and
  `.Language.LanguageCode` is now `.Language.Locale`.

## Working on the site

```sh
cd web
hugo server     # preview at http://localhost:1313/
hugo build      # output in web/public/ (not committed)
```

The example site: `cd web/themes/dimension/exampleSite && hugo server`.

## Deployment

- In the repository settings, Settings → Pages → Source must be **GitHub Actions**.
- The workflow pins Hugo with `HUGO_VERSION` in `.github/workflows/hugo.yml`. When
  you upgrade Hugo locally, update it there too so both builds match.
- The workflow uses `actions/checkout`, `actions/configure-pages`,
  `actions/upload-pages-artifact` and `actions/deploy-pages`; bump their versions
  when GitHub deprecates old ones.

## Later

- Pick a name for the theme and move it to its own repository.
