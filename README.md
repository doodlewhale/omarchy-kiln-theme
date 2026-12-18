# kiln

Charcoal clay, oxidized copper, bone-colored type. A quiet dark theme for Omarchy and Omalauncher.

![preview](preview.png)

The files in this repository are the theme. They sit at the root, which is where `omarchy theme install` and Omalauncher look.

## Install

Publish this repository as `omarchy-kiln-theme`. The install name is `kiln`.

On Omalauncher, paste the repository URL into the theme install.

On Omarchy:

```sh
omarchy theme install https://github.com/doodlewhale/omarchy-kiln-theme
```

After the theme is listed, this works too:

```sh
omarchy theme install kiln
```

## Submit

Omalauncher's theme store reads the catalog at [themes.omarchy.org](https://themes.omarchy.org). That catalog is [omacom/omarchy-theme-registry](https://github.com/omacom/omarchy-theme-registry). A theme is not added by a pull request to [SimonSchubert/omalauncher](https://github.com/SimonSchubert/omalauncher); the launcher ships Omarchy's own themes and installs community ones from this registry.

1. Push this folder to a public repository named `omarchy-kiln-theme`.
2. Add the GitHub topic `omarchy-theme`. Useful extra topics are `warm`, `ceramic` and `minimal`.
3. Set the repository description, for example: "Charcoal clay, oxidized copper, bone-colored type."
4. Open a submission with the [registry's issue template](https://github.com/omacom/omarchy-theme-registry/issues/new?template=submit-theme.yml).

A marketplace install checks out `colors.toml`, `preview.png`, the wallpapers directly in `backgrounds/`, this README and the LICENSE. Omarchy builds btop, the terminals and the shell from `colors.toml`.

## Palette

`mode` is `dark`. Body type on the clay background is above 7:1. The accent and the dim text clear 4.5:1.

| Key | Value | Role |
|-----|-------|------|
| `accent` | `#97c0b6` | Oxidized-copper glaze |
| `background` | `#241f1b` | Charcoal clay |
| `foreground` | `#e2d9cf` | Bone |
| `muted` | `#a39486` | Ash |
| `orange` | `#c4884e` | Raw copper |
| `cyan` | `#7aada6` | Celadon |
| `red` | `#d48978` | Iron |

The rest of the palette, including the splash colours, is in [colors.toml](colors.toml).

## Wallpapers

Three generated photographs, sized 1848×2448 for a Galaxy Z Fold inner screen. The subject sits in the center, so a cover-screen crop keeps it. `preview.png` is a separate 1920×1080 image for the theme switcher and the gallery.

| File | Subject |
|------|---------|
| `1-kiln.jpg` | A bone vase, glaze pooled at the foot. This is the one home uses. |
| `2-shelf.jpg` | Three bowls, copper glaze in the top one. |
| `3-glaze.jpg` | A pour of glaze down crackled slip. |

## License

MIT. See [LICENSE](LICENSE). The wallpapers are original to this theme and covered by that license.
