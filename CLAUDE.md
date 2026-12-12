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

- Runs on old devices back to iOS 9.3 (Safari 9.1): an old iPad and an old iPhone are used as kid screens. The page script is plain ES5 (`var`, `function`, no arrow functions, `let`/`const`, `for...of`, destructuring, spread, template strings, `padStart`, `URL` or `URLSearchParams`). Check with `npx es-check es5` on the extracted script. Use `all(sel)` to loop over elements, because NodeLists aren't iterable on iOS 9. Load vendor scripts with `loadScript()`. Keep vendor files ES5. Keep Firebase at 8.10.1, because 9 and later don't load on old Safari.
- CSS on old Safari: no CSS Grid on iOS 9 (the `@supports not (display:grid)` block near the end of the page rebuilds the same layout with flexbox and margins, so a new grid layout needs a flex version there too); no `min()`, `max()`, `clamp()`, `aspect-ratio`, `inset`, flex `gap`, `place-items` or conic gradients before iOS 12. Put a plain fallback before each modern value. A modern rule that contains `var()` beats an earlier fallback even when the browser can't use it, so put fallbacks after the rule or give them higher specificity. Without conic gradients the page adds `html.noconic` and draws each pie as an SVG path (`arcPath()`). Fonts ship as WOFF2 plus WOFF, because iOS 9 can't read WOFF2.
- Sync on old Safari: browsers without CSS Grid (iOS 9) skip the Firebase SDK, because they can't hold its live connection. `restSync()` reads `rooms/{code}` through Firestore's REST API every 2 seconds while the page is visible and writes with PATCH. Newer browsers use the SDK's live listener. Both go through the same rules, so a new field needs `encode()`/`decode()` to handle its type.
- Sound on old iOS: `unlock()` plays one silent sample inside the first tap, because iOS 9 has no `AudioContext.resume()`.
- Screen theme: set per device and not synced, so it needs no Firestore field. `applyTheme()` in the `<head>` adds `html.dark` or `html.light` before the page draws, from localStorage `timeout-theme` (auto, light or dark). Auto follows `prefers-color-scheme`. Browsers that can't report it (iOS 9 and 10) go dark from 6 pm to 7 am. The dark colors appear twice at the top of the styles (the media query and `html.dark`), so change both together.

- The synced document is `rooms/{family code}` with exactly these fields: name, look, color, secs, bank, total, running, paused, endsAt. A new field means updating `blank()` and `norm()` in `index.html` and the `hasOnly` list in `firestore.rules` together, or writes fail with permission-denied.
- Times are absolute (`endsAt` in epoch ms), so every device counts down on its own clock.
- Kid-facing design: one circle per minute in rows of five, the current circle counts 1 to 60 and empties clockwise like a clock, calm colors, a quiet end chime.
- A Claude-hosted copy of the same app syncs through Claude instead of Firebase. Keep behavior changes in step with it when asked.
