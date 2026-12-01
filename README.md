# cozybadger.de

Cozy Badger's website, built with
[Cress](https://github.com/cozybadgerde/cress) and the
[Woodruff theme](https://github.com/cozybadgerde/cress-themes/tree/trunk/themes/woodruff).

## Motivation

Introduce Cozy Badger with a small German site instead of carrying over the
old product catalogue.

## Description

The German site introduces Cozy Badger, its software, and its services.
It includes a news list, an imprint, and a privacy page. Edit the Markdown
files in `content/` and the site settings in `cress.toml`.

Add news articles in `content/news/` with a `published_at` date and an
`excerpt`. The news list shows the newest articles first. Add product pages
in `content/software/` with an `excerpt`; the software list sorts by title
and does not require dates. Each section's `list.md` holds its introduction.
The lists live at `/news/list/` and `/software/list/` so Cress selects only
pages from the corresponding section.
Cress warns that undated products are omitted from feeds; they still appear
in the software list.

With [mise](https://mise.jdx.dev/) installed, review `mise.toml`, then run:

```sh
mise trust
mise install
mise run check
mise run preview
```

Open the loopback address printed by Cress. Stop the preview with Ctrl-C.
Use `mise run build` to generate `public/`. Cress manages that directory
and `.cress/`; both are ignored by Git.

Hetzner Cloud in Falkenstein is planned for hosting, but no deployment is
configured. The privacy page remains a local draft. Confirm the access-log
fields and seven-day retention before publication.

Woodruff 0.1.2 is copied unchanged from `cozybadgerde/cress-themes` commit
`e6b6aa4a43c2a8c55b73f07dc158fe2a577d99b0`. Its BSD-3-Clause license is
included in `themes/woodruff/LICENSE`. Builds use the local copy without
downloading themes.

The header uses the approved green-on-linen Cozy Badger symbol, copied
unchanged to `static/images/cozy-badger.svg`. Woodruff displays it beside
the site title without theme changes.

Title images live in each page's `.assets/` directory. The supplied badger
illustrations are compressed JPEG copies; originals in `tmp/` are ignored
by Git and are not published. The landing illustration was generated with
AI using the supplied images as references.

## Documentation

- [Cress user guide](https://github.com/cozybadgerde/cress/blob/trunk/docs/USER.md)
- [Content guide](https://github.com/cozybadgerde/cress/blob/trunk/docs/CONTENT.md)
- [Woodruff settings](https://github.com/cozybadgerde/cress-themes/blob/trunk/themes/woodruff/README.md)

## Contributing

Run `mise run check` and `mise run build` before sharing changes.
Use `mise run fmt` to format TOML files.

## Contact

[hello@cozybadger.de](mailto:hello@cozybadger.de)
