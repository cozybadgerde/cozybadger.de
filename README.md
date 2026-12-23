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

## Development

Install [mise](https://mise.jdx.dev/), review `mise.toml`, then run:

```sh
mise trust
mise install
mise run check
mise run preview
```

Open the loopback address printed by Cress. It rebuilds when source files
change; refresh the browser to see the result. Stop the preview with Ctrl-C.
Run `mise run build` to generate `public/` without starting a preview.
Cress manages `public/` and `.cress/`; do not edit or commit either directory.

Run individual checks when needed:

```sh
mise run check:json
mise run check:markdown
mise run check:spelling
mise run check:toml
mise run check:toml-format
```

The JSON check covers the two gomarklint configurations and the Woodruff theme
metadata. `mise run fmt` formats TOML files.

### Local container

Install Docker and start its engine. To build the site and container image:

```sh
mise run container:build
```

The task runs `mise run build` first because the Dockerfile copies the
generated `public/` directory, not the Markdown source. To build and serve
the image locally:

```sh
mise run container:run
```

Open [the local site](http://localhost:18080/). The container binds
to the local machine only and runs in the foreground. Stop it with Ctrl-C;
Docker removes the stopped container. Changes are not applied automatically:
stop and rerun the task to rebuild the site and image. If port 18080 is in
use, stop the other service or run the image with a different host port:

```sh
docker run --rm -p 127.0.0.1:18081:8080 cozybadger-site:local
```

Open [the alternate local port](http://localhost:18081/) for that command.

### Publishing a container

GitHub Actions checks branch pushes and pull requests, including a container
build. To publish an image to
`ghcr.io/cozybadgerde/cozybadger.de`, create and push a tag in the format
`vYYYY.MM.DD.N`, where `N` starts at 1 and increases for each release that
day. Tag the commit you intend to release. For example:

```sh
git tag v2026.12.18.1
git push origin v2026.12.18.1
```

The workflow checks and builds the tagged commit before publishing it with
both the version tag and `latest`. `latest` points to the most recently
published release, not necessarily the newest date. After publishing, the
workflow requests a Sliplane deployment of the versioned image. Configure
the registry service in Sliplane and save its complete deploy-hook URL as the
GitHub Actions secret `SLIPLANE_DEPLOY_HOOK_URL`; treat the URL as a password.
The [Sliplane guide](https://docs.sliplane.io/guides/github-actions/) covers
registry access and hook rotation.

Check the Actions run and the deployment status in Sliplane. A successful hook
request does not confirm that the deployment is healthy. If the hook fails,
the image is already published; correct the issue and rerun the failed deploy
job without republishing the image. Validation saves the built site as a
workflow artifact for the publish job. Rerunning the publish job also updates
`latest`, even for an older release. The image is built for Linux x86-64;
configure GHCR package visibility and registry access as needed.

## Documentation

- [Cress user guide](https://github.com/cozybadgerde/cress/blob/trunk/docs/USER.md)
- [Content guide](https://github.com/cozybadgerde/cress/blob/trunk/docs/CONTENT.md)
- [Woodruff settings](https://github.com/cozybadgerde/cress-themes/blob/trunk/themes/woodruff/README.md)

## Contributing

Run `mise run check` and `mise run build` before sharing changes.
Use `mise run fmt` to format TOML files.

## Contact

Contact Cozy Badger:

- Website: [cozybadger.de](https://www.cozybadger.de/)
- Email: [hello@cozybadger.de](mailto:hello@cozybadger.de)
- Development: [devel@cozybadger.de](mailto:devel@cozybadger.de)
- GitHub: [cozybadgerde](https://github.com/cozybadgerde/)
- LinkedIn: [cozybadgerde](https://www.linkedin.com/company/cozybadgerde)

## License

The website's code is licensed under [BSD 3-Clause](LICENSE) © Daniel Schier.
Signika and Poppins are licensed under the SIL Open Font License 1.1; their
license and copyright notices are in `static/fonts/`. The fonts are served
locally and use the Latin character subset provided by Google Fonts.
