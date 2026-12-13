# Pi Themes

A collection of terminal color themes for [Pi](https://pi.dev/). The first theme, **Ink & Copper**, pairs warm text and a copper accent with quiet panels. It is designed for dark terminals and does not change Pi’s layout or editing behavior.

## Install

After the npm package is published:

```sh
pi install npm:pi-themes-flaminigo
```

Or install directly from GitHub:

```sh
pi install git:github.com/flaminigo/pi-themes
```

In Pi, open `/settings` and choose **Ink & Copper** by its theme ID, `ink-copper`, or preview it for one run:

```sh
pi --use-theme ink-copper
```

If you already load a local copy or symlink with the same theme ID, remove that duplicate registration first. The package contains only themes. [Pi Soft Prompt](https://github.com/flaminigo/pi-open-ui/tree/main/packages/soft-prompt) is an optional, separate extension.

## Develop

Preview the theme without installing the collection:

```sh
pi --theme ./themes/ink-copper.json --use-theme ink-copper
```

Use a disposable Pi home if you already have `ink-copper` installed. Tested with Pi 1.10.0. A truecolor terminal is recommended.

MIT licensed; see [LICENSE](LICENSE).
