# Third-party files

These files are copied here so the timer keeps working even if the sites they came from change.

| File | Source | Version | License |
|---|---|---|---|
| firebase-app.js, firebase-firestore.js | Firebase JS SDK (npm package `firebase`), classic browser builds | 8.10.1 | Apache-2.0 |
| qrcode.js | qrcode-generator by Kazuhiko Arase (npm package `qrcode-generator`), classic build | 2.0.4 | MIT |
| fonts/fredoka-*.woff2 | Fredoka (npm package `@fontsource/fredoka`) | 5.3.1 | SIL Open Font License 1.1 |
| fonts/nunito-*.woff2 | Nunito (npm package `@fontsource/nunito`) | 5.3.1 | SIL Open Font License 1.1 |

Changes made: the source map comments were removed from the Firebase files.

Firebase is pinned at 8.10.1 on purpose. Its classic builds run on old iPhones back to iOS 10.3, and one is used as a kid screen. Firebase 9 and later ship only as modern modules that iOS 10 can't load, which leaves the page blank. Version 8 uses the older "namespaced" API (`firebase.firestore().collection(...).doc(...)`), and its snapshots have `exists` as a property, not a method.
