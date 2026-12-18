# Agent instructions

## Repository purpose

This is Cozy Badger's German marketing and news website. Cress
generates the site from Markdown content and the local Woodruff theme.
The audience is small businesses and solopreneurs; keep customer-facing
language plain, helpful, and specific.

## Setup and commands

Use mise for the pinned repository tools:

```bash
mise trust
mise install
```

Run the full validation:

```bash
mise run check
```

Run individual checks:

```bash
mise run check:json
mise run check:markdown
mise run check:spelling
mise run check:toml
mise run check:toml-format
```

Format TOML:

```bash
mise run fmt
```

Build and preview the site:

```bash
mise run build
mise run preview
```

For the local container and GHCR release workflows, follow the
[development instructions](README.md#development). `mise run container:build`
builds the site before the image; `mise run container:run` rebuilds and serves
it on `localhost:18080`.

There is no test suite. `mise run check` runs the automated checks, and
`mise run build` verifies Cress can render the site.

Use the Playwright MCP server for visual confirmation of the local preview.
Check the landing page and changed pages at desktop and mobile widths after
site or theme changes.

## Architecture

- `content/` contains the source pages. Each Markdown file uses TOML-style
  frontmatter between `+++` delimiters.
- `cress.toml` contains site metadata, the theme selection, brand settings,
  and navigation.
- `themes/woodruff/` is a local copy of Woodruff. Cress renders it
  through Go templates and reads locale strings from `themes/woodruff/locales/`.
- `static/` contains files copied unchanged into the site, such as the
  favicon and header logo.
- `public/` and `.cress/` are generated directories and must not be edited
  or committed.
- Page title images use a sibling `.assets/` directory, for example
  `content/index.assets/landing.jpg`. Keep original or large source images
  in ignored `tmp/`.

## Content conventions

- Write pages in German, unless a page is an external or technical reference.
- Add news articles under `content/news/` with `published_at` and `excerpt`.
  `content/news/list.md` declares `order = "published_at"` and renders the
  section at `/news/list/`.
- Add software pages under `content/software/` with `excerpt`. The section
  list uses `order = "title"` and renders at `/software/list/`; product pages
  do not need `published_at`.
- Set meaningful `title`, `description`, and `excerpt` values for public
  pages. Use `type = "landing"` for the landing page and `type = "list"` for
  section list pages.
- Prefer direct Markdown links. A paragraph containing only a link can be
  rendered by Woodruff as a button.
- Add title images with `src`, `alt`, `caption`, and `focus` where needed.
  The theme uses `focus = "right"`, `"top"`, or a corner such as
  `"bottom-right"` for cropping.
- Follow the existing Markdown lint settings: root README checks use
  `.gomarklint.json`, while `content/.gomarklint.json` applies to content.
  Headings start at level 2 in content files.
- Follow the existing copyright, attribution, and license boundaries in
  `README.md`. Do not alter Woodruff's copied files or license metadata.
