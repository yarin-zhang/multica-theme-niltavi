# For agents

[Repository](../../README.md)

This repository is a Multica theme: `manifest.json`, `theme.css`, and the font in `fonts/`. Read Multica's [theming guide](https://github.com/multica-ai/multica/blob/main/docs/theming.md) before changing it. Colors come from the [Niltavi UI palette](https://github.com/niltavi/niltavi-ui/blob/main/src/theme/palette.css) and its [semantic tokens](https://github.com/niltavi/niltavi-ui/blob/main/src/theme/niltava.css).

## Edit

- Set variables only on `.theme-light` and `.theme-dark`. Use the public variables and `data-mc` anchors from the theming guide.
- Write every measured color as a literal `oklch()` value. The checker cannot read `color-mix()`, so resolve mixes before committing. `color-mix()` with `transparent` is fine for scrollbars, underlines, and highlights.
- Private variables start with `--nt-` and must be read with `var()` in the same file.
- Keep shadows flat and separate surfaces with the border variables.
- Name font families only in `--font-ui` and `--font-content-latin`, without a generic fallback.

To preview changes live, symlink this folder into Multica Desktop's themes folder (**Settings → Appearance → Open themes folder**). Saving `theme.css` updates every open window.

## Check

Run Multica's checker from a sparse clone, with Node 22.18 or newer. It must pass with 0 errors and 0 warnings in both modes.

```sh
git clone --depth 1 --filter=blob:none --sparse https://github.com/multica-ai/multica.git multica
git -C multica sparse-checkout set docs scripts packages/core packages/ui
node multica/scripts/theme-check.mjs path/to/this/folder
```

## Release

1. Bump `version` in `manifest.json`.
2. Commit, tag the commit with the same version (`v1.0.1`), and push the tag.
3. The release workflow builds `theme.zip` and attaches it to the release. Download it and run the checker on the zip.
