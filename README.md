# Pi Themes

A collection of terminal color themes for [Pi](https://pi.dev/). These palettes change colors only, not Pi’s layout or editing behavior.

| Theme ID | Appearance | Palette |
| --- | --- | --- |
| `ink-copper` | Dark | Warm white text, copper accents, and quiet charcoal panels. |
| `moon-lavender` | Dark | Catppuccin-inspired navy, lavender focus, and soft pastel syntax. |
| `neon-midnight` | Dark | Tokyo Night-inspired blue-black panels with bright blue, teal, and violet. |
| `amber-moss` | Dark | Gruvbox-inspired warm charcoal, gold, olive, and moss-gray. |
| [`tide-coral`](previews/tide-coral.png) | Dark | Deep-sea teal with coral accents, seafoam strings, and sandy gold. |
| [`pine-frost`](previews/pine-frost.png) | Dark | Evergreen shadows with icy blue focus, lichen headings, and heather keywords. |
| [`plum-sakura`](previews/plum-sakura.png) | Dark | Plum dusk with cherry-blossom pink, wisteria, and matcha green. |
| [`onyx-citron`](previews/onyx-citron.png) | Dark | Near-black and neutral gray with one bright citron accent and soft pastel syntax. |
| `paper-blue` | Light | GitHub-inspired white, crisp dark text, blue accents, and soft gray panels. |
| [`linen-sage`](previews/linen-sage.png) | Light | Warm linen with sage green, terracotta, and deep teal ink. |
| [`petal-wine`](previews/petal-wine.png) | Light | Blush paper with wine red, violet, and deep teal ink. |

For best contrast, use a terminal background that matches the theme’s light or dark appearance.

Linked theme IDs open a preview, drawn on the theme’s own `pageBg` color.

## Install

```sh
pi install npm:pi-tui-themes
```

Or install directly from GitHub:

```sh
pi install git:github.com/flaminigo/pi-themes
```

In Pi, open `/settings` → **Theme** and pick a theme ID from the table, or preview one for a single run:

```sh
pi --use-theme moon-lavender
```

If you already load a local copy or symlink with the same theme ID, remove that duplicate registration before updating. Existing npm installs can use `pi update npm:pi-tui-themes`. The package contains only themes. [Pi Soft Prompt](https://github.com/flaminigo/pi-open-ui/tree/main/packages/soft-prompt) is an optional, separate extension.

## Develop

Preview the theme without installing the collection:

```sh
pi --theme ./themes/ink-copper.json --use-theme ink-copper
```

Use a disposable Pi home if you already have `ink-copper` installed. Tested with Pi 1.10.0. A truecolor terminal is recommended.

MIT licensed; see [LICENSE](LICENSE).
