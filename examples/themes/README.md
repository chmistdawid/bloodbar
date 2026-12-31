# Bloodbar themes

Each JSON file is a complete configuration for the bar and its popups.
Midnight keeps the original dimensions. Graphite uses the least vertical space.

| Theme | Palette | Height | Margin |
| --- | --- | ---: | ---: |
| [Midnight](midnight.json) | Deep navy and cyan | 34 px | 10 px |
| [Ember](ember.json) | Warm charcoal and amber | 32 px | 6 px |
| [Graphite](graphite.json) | Edge-to-edge monochrome | 28 px | 0 px |
| [Linen](linen.json) | Ivory, espresso and rust | 36 px | 12 px |
| [Glacier](glacier.json) | Ice blue, ink and cobalt | 32 px | 4 px |
| [Orchid](orchid.json) | Aubergine and lilac | 38 px | 12 px |

## Try a theme

From the project root, start Bloodbar with one file. If Bloodbar is already
running, stop that instance first or use the live reload instructions below.

```sh
./build/bloodbar --config examples/themes/linen.json
```

## Switch without restarting

Use a working copy so edits leave the examples intact. Start this once from
the project root.

```sh
mkdir -p build
cp examples/themes/midnight.json build/preview.json
./build/bloodbar --config build/preview.json
```

In another terminal at the project root, replace the working copy. Bloodbar
checks for changes every half second.

```sh
cp examples/themes/orchid.json build/preview.json
```

To restore the original charcoal style, copy `config.example.json` to
`build/preview.json`. To keep a theme, use it as your
[default config](../../README.md#configuration). If you already have custom
settings such as `ipcSocket`, merge the style fields into your file.

## Customize the palette

- `background`, `popup` and `border` control the panel surfaces and outlines.
- `bright` colors the clock and active workspace. `secondary` colors the window
  title and most icons. `text` and `dim` cover regular and subdued labels.
- `hover`, `selected` and `attention` are fills behind the text. Keep the
  labels readable against all three.

Use `#RRGGBB` for opaque colors or append an alpha byte for transparency.
For example, `#101827E6` is about 90% opaque. During live reload, omitted
style fields reset to the built-in defaults just like a cold load, and an
omitted `reloadMs` resets to 500. The examples specify every color so switching
from a light theme to a dark one replaces the entire palette. An invalid edit
keeps the last good configuration until the file is fixed.
