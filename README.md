# Skepter Themes

Full themes for **Skepter OS**, served live to the in-app Theme Store
(Skepter OS 2.1 and later). The app fetches `themes.json` from this
repo when the store opens — publishing a new theme here makes it
appear in the store with no app update.

## Manifest format

```json
{
  "themes": [
    {
      "id": "ocean-deep",
      "name": "Ocean Deep",
      "accent": "#0A84FF",
      "fontChoice": 1,
      "glassStyle": 0,
      "wallpaper": "wallpapers/ocean-deep.jpg",
      "icons": {
        "com.whatsapp": "icons/ocean-deep/whatsapp.png"
      }
    }
  ]
}
```

- `accent` — hex colour; also tints the Dynamic Island.
- `fontChoice` — 0 Default, 1 Sans, 2 Serif, 3 Mono (system fonts).
- `glassStyle` — 0 Frosted, 1 Clear, 2 Smoky, 3 Aurora.
- `wallpaper` — optional path (relative to the repo root) applied
  through the app's custom-wallpaper path.
- `icons` — optional map of Android package name to a PNG path.
  Icons are registered through the app's custom-icon store, so they
  behave exactly like a hand-picked custom icon.

## Starter themes

Two complete starter themes ship in the repo so the store is never
empty: **Ocean Deep** and **Sunset Gold**. Their wallpapers and icons
are simple programmatically drawn starter art (gradients and initial
letters), included so the pipeline is proven end to end; richer art
can replace the files at the same paths at any time.
