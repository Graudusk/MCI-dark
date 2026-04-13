# Changelog

## 1.2.1

### Moss Cyan Indigo Dark — Bracket & punctuation fix

- Fixed remaining purple/indigo glow on brackets and parentheses
- Added explicit overrides for language-specific punctuation scopes:
  - `punctuation.section.*`
  - `punctuation.definition.*`
  - `meta.block`, `meta.group`, etc.
- Ensured all brackets, parentheses, and structural delimiters use a neutral tone
- Removed unintended color leakage from semantic/token scope overlaps

### Result

- Eliminated visual “glow” and blur on structural characters
- Improved readability in JS/TS/JSX, especially in nested code
- Reduced visual noise for users with astigmatism

## 1.2.0

### Moss Cyan Indigo Dark — Major readability overhaul

- Rebuilt the theme from scratch to improve readability and reduce visual strain
- Removed saturated purple/indigo tones that caused glow and blur (especially on brackets and punctuation)
- Replaced “electric indigo” with a softer, more blue-leaning indigo palette
- Shifted overall color balance toward more **earthy tones**:
  - moss green, lime, and warm yellow now carry more of the visual structure
  - cyan remains as a crisp accent for functions and operators
- Neutralized punctuation (brackets, parentheses, delimiters) to reduce visual noise and bloom
- Improved contrast using luminance/value instead of saturation alone
- Updated terminal ANSI colors to align with the softer indigo and earthy palette
- Reduced reliance on purple/magenta across the theme to avoid eye strain

### Accessibility improvements

- Tuned for users with **astigmatism**:
  - reduced glow/bloom from high-saturation colors on dark backgrounds
- Adjusted palette for **mild deutan (red-green color vision deficiency)**:
  - improved distinction using brightness and hue separation
  - reduced dependence on red/green contrast alone

### Cleanup

- Removed duplicate and conflicting token color rules
- Improved consistency across editor, UI, and terminal colors
- Better separation between syntax groups (keywords, types, functions, properties, JSON keys)

---

This update prioritizes long-session readability over visual intensity while preserving the original moss/cyan/indigo identity.

## 1.1.1

- Refined Moss Cyan Indigo Dark for cleaner blue-indigo balance and calmer long-session readability
- Refined Midnight Synthwave Contrast with softer rose-magenta and periwinkle tones to reduce glow
- Improved UI chrome coverage for toolbar, tab-adjacent actions, menus, quick input, and editor widgets
- Aligned terminal ANSI colors with the updated editor palettes for more coherent prompt and path tones
- Cleaned up conflicting token scopes and added semantic token color mappings for more consistent highlighting

## 1.1.0

- Added support for multiple themes in one extension
- Included Moss Cyan Indigo Dark
- Included Midnight Synthwave Contrast
- Improved palette coherence and contrast
- Adjusted indigo and terminal blue tones for better readability
- Tuned themes to reduce harsh glow and visual blur

## 1.0.0

- Initial release
