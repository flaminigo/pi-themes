# Pi Themes

A collection of terminal color themes for [Pi](https://pi.dev/). These palettes change colors only, not Pi’s layout or editing behavior.

| Theme ID | Appearance | Palette |
| --- | --- | --- |
| `ink-copper` | Dark | Warm white text, copper accents, and quiet charcoal panels. |
| `moon-lavender` | Dark | Catppuccin-inspired navy, lavender focus, and soft pastel syntax. |
| `neon-midnight` | Dark | Tokyo Night-inspired blue-black panels with bright blue, teal, and violet. |
| `amber-moss` | Dark | Gruvbox-inspired warm charcoal, gold, olive, and moss-gray. |
| `paper-blue` | Light | GitHub-inspired white, crisp dark text, blue accents, and soft gray panels. |

For best contrast, use a terminal background that matches the theme’s light or dark appearance.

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
