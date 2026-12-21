# Theming and Styles

PicAudio includes a dynamic theming engine that binds all UI colors, font properties, margins, and border radii to semantic design tokens.

---

## Semantic Tokens

All QML elements bind to the singleton `Theme` token object:

```qml
Rectangle {
    color: Theme.background
    border.color: Theme.panelBorder
    radius: Theme.cornerRadiusSmall
}

Text {
    text: "Track Title"
    font.family: Theme.fontFamily
    font.pixelSize: Theme.fontSizeBase
    color: Theme.textPrimary
}
```

### Core Token Reference

| Token | Type | Description |
|---|---|---|
| `Theme.background` | `color` | Main application window background |
| `Theme.surface` | `color` | Primary panel and container background |
| `Theme.surfaceElevated` | `color` | Elevated cards and floating popups |
| `Theme.accent` | `color` | Brand accent color |
| `Theme.accentHover` | `color` | Accent color on mouse hover |
| `Theme.textPrimary` | `color` | High-contrast main text |
| `Theme.textSecondary` | `color` | Secondary metadata and tag text |
| `Theme.textMuted` | `color` | Dimmed/subtle auxiliary text |
| `Theme.panelBorder` | `color` | Container borders and divider lines |
| `Theme.selection` | `color` | Highlight and selection background |
| `Theme.sliderTrack` | `color` | Unfilled groove background for sliders and progress controls |
| `Theme.sliderTrackFilled` | `color` | Active/filled progress bar for sliders and seekbars |
| `Theme.sliderHandle` | `color` | Normal thumb handle color for sliders |
| `Theme.sliderHandleHover` | `color` | Hovered thumb handle color for sliders |

---

## Creating Custom Themes

Themes are stored as JSON files under `themes/` or the user config path (`~/.local/share/PicAudio/themes/`):

```json
{
  "name": "Nordic Frost",
  "id": "nordic_frost",
  "author": "Community",
  "version": "1.0",
  "colors": {
    "background": "#2e3440",
    "surface": "#3b4252",
    "surfaceElevated": "#434c5e",
    "accent": "#88c0d0",
    "accentHover": "#81a1c1",
    "textPrimary": "#eceff4",
    "textSecondary": "#d8dee9",
    "textMuted": "#4c566a",
    "panelBorder": "#4c566a",
    "selection": "#434c5e",
    "sliderTrack": "#4c566a",
    "sliderTrackFilled": "#88c0d0",
    "sliderHandle": "#88c0d0",
    "sliderHandleHover": "#81a1c1"
  }
}
```

PicAudio supports instant hot-reloading: changing the theme in **Preferences → General & Appearance** updates the entire UI immediately without restart.

---

## Dynamic Theme Overrides via Plugins

PicAudio supports runtime dynamic theme overrides through the C ABI `PICAUDIO_CAP_THEME` capability (`PicAudioThemeVtable` and `host->set_theme_overrides`). Plugins can synchronize colors with Pywal palettes, desktop wallpaper accents, or OS accents, and overrides are automatically cleared when the plugin is unloaded. See [[Plugin Developer Guide|Plugin-Developer-Guide#6-dynamic-theming-picaudio_cap_theme]] for details.
