# Huecrack

A one-player 3D code-breaking game for iPhone. Crack the hidden colour code before your guesses run out: 20 levels, an endless run and free play. Works offline once installed.

Play: https://jjjllla.github.io/huecrack/

To install on iPhone, open the link in Safari, tap Share, then Add to Home Screen. Open it once from its icon while online.

## Files

- `index.html`: the whole game (styles, rules, 3D scene)
- `three.min.js`: three.js r158 (MIT licence)
- `lexend.woff2`: Lexend typeface (SIL Open Font License)
- `sw.js`, `manifest.webmanifest`, `icon-v2-*.png` (drawn from `icon.svg`): offline support and home screen icon

There is no build step. Bump `CACHE` in `sw.js` when you release a change.
