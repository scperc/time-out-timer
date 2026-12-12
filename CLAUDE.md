# Time out timer

A time out timer for our preschooler. Parents add minutes from a phone remote, and a kid screen on a tablet shows one circle per minute and counts down. It's a static site on GitHub Pages that syncs through Firestore. Firebase and Pages setup is in `README.md`.

## Layout

- `index.html`: the whole app (markup, styles, script). No build step.
- `config.js`: Firebase web settings. Not secret: `firestore.rules` and the family code protect the data.
- `firestore.rules`: paste into Firebase console > Firestore Database > Rules after any change.
- `vendor/`: third-party copies (Firebase JS SDK 8.10.1 and qrcode-generator as classic scripts, plus fonts). See `vendor/THIRD-PARTY.md`. Load nothing from a CDN.

## Run locally

Run `python -m http.server 8000` in this folder and open http://localhost:8000. With `config.js` left as `null`, it runs on one device only.

## Conventions

- Runs on old iPhones back to iOS 10.3 (Safari 10.1), because an old iPhone is used as a kid screen. Keep the page script to ES2017 (check with `npx es-check es2017` on the extracted script): no `import()`, `??`, `?.`, object spread or `Object.hasOwn`. Load vendor scripts with `loadScript()`. Keep vendor files ES5 (`npx es-check es5`). Keep Firebase at 8.10.1; 9 and later don't load on iOS 10.
- CSS on iOS 10: no `min()`, `max()`, `clamp()`, `aspect-ratio`, `inset`, flex `gap`, `place-items` or conic gradients. Put a plain fallback value before each modern one, and use grid with `grid-gap` instead of flex `gap`. Without conic gradients (iOS 10 to 12.1) the page adds `html.noconic` and draws each pie as an SVG path (`arcPath()`), so the circles still empty clockwise. A modern rule containing `var()` beats an earlier fallback even when the browser can't draw it, so put fallbacks after the rule or give them higher specificity.

- The synced document is `rooms/{family code}` with exactly these fields: name, look, color, secs, bank, total, running, paused, endsAt. A new field means updating `blank()` and `norm()` in `index.html` and the `hasOnly` list in `firestore.rules` together, or writes fail with permission-denied.
- Times are absolute (`endsAt` in epoch ms), so every device counts down on its own clock.
- Kid-facing design: one circle per minute in rows of five, the current circle counts 1 to 60 and empties clockwise like a clock, calm colors, a quiet end chime.
- A Claude-hosted copy of the same app syncs through Claude instead of Firebase. Keep behavior changes in step with it when asked.
