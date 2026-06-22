# KvGlass

A transparent, glass-inspired Kvantum widget theme for Qt5/Qt6 and KDE Plasma 5/6.

## Authors

- Victor Calles
- Dan Denkijin
- Owl Alpha

## License

GPL

## Installation

Copy this directory to one of the following locations:

- **User install:** `~/.config/Kvantum/KvGlass/`
- **System-wide:** `/usr/share/Kvantum/KvGlass/`

Then select **KvGlass** in Kvantum Manager.

### Requirements

- Kvantum theme engine installed
- For blur/translucency effects on Qt6 apps: Kvantum ≥1.1.0 (requires KF6 WindowEffects)

## Theme Structure

| File | Description |
|------|-------------|
| `KvGlass.kvconfig` | Theme configuration — colors, widget rendering hints, layout |
| `KvGlass.svg` | SVG canvas containing all widget graphics (1,355 element IDs) |

## Color Scheme

A dark theme with blue highlight accents:

| Role | Color |
|------|-------|
| Window background | `#3D3D3E` |
| Base (text inputs) | `#282828` |
| Button | `#3D3D3E` |
| Highlight | `#4a90d9` |
| Text | `white` |
| Disabled text | `#A0A0A0` |

## Features

- Translucent window backgrounds (`translucent_windows=true`)
- Blur behind translucent windows (`blurring=true`)
- Popup menu blur (`popup_blurring=true`)
- Animated state transitions (`animate_states=true`)
- Dark theme with glass/transparent aesthetic

## Compatibility

- **Qt5 / Plasma 5:** Full support
- **Qt6 / Plasma 6:** Compatible (blur requires Kvantum ≥1.1.0)

## Version History

- **Original** (2017) — Initial release for Qt5/Plasma 5
- **Qt6 Update** (2026) — Added missing `[Focus]` section, `splitter_width` key, updated opaque app list, added 129 missing widget state elements (disabled/pressed/toggled/focused) for complete Qt6 widget coverage
