# Tokyo Night for Multica

Tokyo Night blue and violet in its original light and night palettes.

Independent palette port for Multica’s community theme store. See [NOTICE.md](NOTICE.md) for original authors, pinned sources and accessibility adaptations.

## Modes

Supports the original light and dark palettes.

## Install

After the registry PR is merged and indexed, find this theme under **Settings → Appearance → Manage**. Before indexing, import `theme.zip` from the release.

## Preview

Screenshots below use Multica’s official network-isolated preview fixture with synthetic content, not a live workspace.

![Tokyo Night dark preview](screenshots/dark.png)

![Tokyo Night light preview](screenshots/light.png)

## License

MIT. Upstream notices are retained in [LICENSE](LICENSE); attribution and sources are in [NOTICE.md](NOTICE.md).

## Validate and package

In a Multica checkout with its dependencies installed:

```sh
pnpm theme:check /path/to/this-theme
pnpm theme:preview /path/to/this-theme --out preview
```

Build the release from this repository:

```sh
python3 -m zipfile -c theme.zip manifest.json theme.css LICENSE NOTICE.md
```

The release tag must match manifest version `1.0.0`, with an optional `v` prefix.
