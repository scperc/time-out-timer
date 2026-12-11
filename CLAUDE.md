# Time out timer

A time out timer for our preschooler. Parents add minutes from a phone remote, and a kid screen on a tablet shows one circle per minute and counts down. It's a static site on GitHub Pages that syncs through Firestore. Firebase and Pages setup is in `README.md`.

## Layout

- `index.html`: the whole app (markup, styles, script). No build step.
- `config.js`: Firebase web settings. Not secret: `firestore.rules` and the family code protect the data.
- `firestore.rules`: paste into Firebase console > Firestore Database > Rules after any change.
- `vendor/`: third-party copies (Firebase JS SDK 13.5.0, qrcode-generator, fonts). See `vendor/THIRD-PARTY.md`. Load nothing from a CDN.

## Run locally

Run `python -m http.server 8000` in this folder and open http://localhost:8000. With `config.js` left as `null`, it runs on one device only.

## Conventions

- The synced document is `rooms/{family code}` with exactly these fields: name, look, color, secs, bank, total, running, paused, endsAt. A new field means updating `blank()` and `norm()` in `index.html` and the `hasOnly` list in `firestore.rules` together, or writes fail with permission-denied.
- Times are absolute (`endsAt` in epoch ms), so every device counts down on its own clock.
- Kid-facing design: one circle per minute in rows of five, the current circle counts 1 to 60 and empties clockwise like a clock, calm colors, a quiet end chime.
- A Claude-hosted copy of the same app syncs through Claude instead of Firebase. Keep behavior changes in step with it when asked.
