# Niltavi

The [Niltavi UI](https://ui.niltavi.com) look for [Multica](https://multica.ai): warm paper and forest ink in light mode, deep night blue in dark mode, a niltava-blue accent, hairlines instead of drop shadows, and DM Sans.

Install it from **Settings → Appearance → Manage** in Multica, or download `theme.zip` from the latest release and import it.

## Develop

Symlink this folder into Multica Desktop's themes folder (**Settings → Appearance → Open themes folder**); saving `theme.css` updates every open window.

Check it from a checkout of `multica-ai/multica`:

```sh
pnpm theme:check <this folder>
```

To release, bump `version` in `manifest.json`, tag the commit with the same version and push the tag. The workflow attaches `theme.zip`.

## License

MIT. DM Sans is licensed under the SIL Open Font License, see `fonts/DM-Sans-OFL.txt`.
