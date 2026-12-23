# Dimension (Hugo theme)

A Hugo port of [Dimension](https://html5up.net/dimension) by HTML5 UP: a one-page
site with a header, a menu, and pop-up panels ("articles") that open with a depth
effect.

Requires Hugo 0.158 or later (the standard edition is enough; no Sass is compiled).

## Quick start

```sh
cd exampleSite
hugo server
```

## Site configuration

The theme can't set these for you, because Hugo doesn't read them from a theme's
config. Add them to your site's `hugo.toml`:

```toml
theme = "dimension"

# Everything lives on the home page.
disableKinds = ["taxonomy", "term", "section", "rss", "sitemap"]

# Content pages are panels on the home page; don't render them on their own.
[[cascade]]
  [cascade.build]
    render = "never"
    list = "always"
  [cascade.target]
    kind = "page"
```

Parameters (all optional):

```toml
[params]
  description = "Tagline under the title. Markdown allowed."
  logoIcon = "fa-gem"            # Font Awesome class for the round logo
  background = "images/bg.jpg"   # background image, relative to the site root
  copyright = "&copy; Your Name" # footer text; defaults to "© <title>"

  [[params.social]]              # icons rendered by the {{< social >}} shortcode
    name = "GitHub"
    icon = "brands fa-github"
    url = "https://github.com/you"
```

## Content

Each top-level page in `content/` is one menu item, ordered by `weight`.

A page with a body becomes a pop-up panel whose id is the file name, so
`content/about.md` opens at `#about`:

```markdown
---
title: About
weight: 20
image: images/about.jpg   # optional, shown at the top of the panel
imageAlt: A short description
---

Some text.
```

A page with `link` in its front matter becomes a plain menu link instead of a panel:

```markdown
---
title: Blog
weight: 30
link: https://example.com/blog/
---
```

## Shortcodes

- `{{< button href="/path/" label="Text" icon="solid fa-utensils" primary="true" >}}`:
  a button; `icon` and `primary` are optional.
- `{{< social >}}`: the icons from `params.social`.

## Customizing

- `layouts/_partials/head-extra.html` is empty; override it in your site to add
  favicons, analytics and so on.
- `assets/css/main.css` is the template's compiled stylesheet, used as is. The Sass
  sources it was built from are in `assets/sass/` for reference; they aren't compiled.
  It differs from the original in two ways:
  - Image paths are `../images/` instead of `../../images/`, because the CSS is
    served from `/css/`.
  - The `@import url(fontawesome-all.min.css);` line is removed. Hugo only publishes
    assets a template asks for, so the import pointed to a file that wasn't there
    and no icons showed. `head.html` now loads `fontawesome-all.min.css` as a
    separate stylesheet. (`assets/sass/main.scss` still has the import; drop it if
    you ever compile the Sass.)
- `assets/js/main.js` differs from the original in how panels use the browser
  history. Opening a panel still adds one history entry, so Back closes it. But
  closing a panel (Close button, clicking outside, Esc) now steps back over that
  entry instead of adding another. Once the panels are closed, one press of Back
  leaves the site, however many panels were opened. If the page was loaded at a
  panel's link (`/#name`), closing just removes the hash without adding an entry.

## Credits and license

Design: [HTML5 UP](https://html5up.net), released under the
[Creative Commons Attribution 3.0](https://html5up.net/license) license
(see `LICENSE.txt`). The license requires attribution; the footer credit does this,
so please keep it.

Bundled: [Font Awesome](https://fontawesome.com) and [jQuery](https://jquery.com),
as shipped with the original template.
