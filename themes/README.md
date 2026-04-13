# MCI Dark Themes

A dark VS Code theme pack with two distinct themes:

- **Moss Cyan Indigo Dark** — a calm, muted dark theme built around lime, cyan, moss, and softened indigo
- **Midnight Synthwave Contrast** — a higher-contrast synthwave-inspired theme with neon energy, but tuned to stay readable

This extension is designed for people who want dark themes with strong visual structure, cleaner syntax separation, and less of the usual glowing blue-purple nonsense.

---

## Included themes

### Moss Cyan Indigo Dark

A lower-glare dark theme with:

- softened indigo tones shifted away from overly purple neon
- moss and lime accents for structure without harsh saturation
- cyan highlights for functions and UI accents
- reduced visual shimmer for users sensitive to blue/purple bloom

Best for:

- long coding sessions
- lower eye strain
- users with astigmatism who find saturated violet or electric blue uncomfortable

### Midnight Synthwave Contrast

A more vivid synthwave theme with:

- dark navy background
- bright cyan, magenta, violet-blue, and warm yellow accents
- stronger contrast and more dramatic syntax separation
- carefully controlled neon so it stays coherent instead of turning into a gas station rave

Best for:

- higher-contrast editing
- users who want more visual punch
- synthwave aesthetics without total chaos

---

## Design goals

These themes were built with a few practical goals:

- **dark background first**
- **clear token separation**
- **reduced blur and glow for astigmatism-sensitive users**
- **coherent palette instead of random neon soup**
- **good terminal integration with editor colors**

A lot of dark themes look cool for six minutes and then start punching your eyes. These are meant to hold up better over time.

---

## Recommended font settings

Theme files do **not** control editor fonts.  
Add this to your VS Code `settings.json` if you want the intended font pairing:

```json
{
  "editor.fontFamily": "Ubuntu Mono, monospace",
  "terminal.integrated.fontFamily": "Ubuntu Mono",
  "debug.console.fontFamily": "Ubuntu Mono",
  "scm.inputFontFamily": "Ubuntu",
  "editor.fontLigatures": false
}
```
