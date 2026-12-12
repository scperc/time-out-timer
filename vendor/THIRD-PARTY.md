# Third-party files

These files are copied here so the timer keeps working even if the sites they came from change.

| File | Source | Version | License |
|---|---|---|---|
| firebase-app.js, firebase-firestore.js | Firebase JS SDK (npm package `firebase`), classic browser builds | 8.10.1 | Apache-2.0 |
| qrcode.js | qrcode-generator by Kazuhiko Arase (npm package `qrcode-generator`), classic build | 2.0.4 | MIT |
| fonts/fredoka-*.woff2, fonts/fredoka-*.woff | Fredoka (npm package `@fontsource/fredoka`) | 5.3.1 | SIL Open Font License 1.1 |
| fonts/nunito-*.woff2, fonts/nunito-*.woff | Nunito (npm package `@fontsource/nunito`) | 5.3.1 | SIL Open Font License 1.1 |

Changes made: the source map comments were removed from the Firebase files.

Firebase is pinned at 8.10.1 on purpose. Its classic builds run on old devices back to iOS 9.3, and an old iPad and iPhone are used as kid screens. Firebase 9 and later ship only as modern modules that iOS 10 can't load, which leaves the page blank. Version 8 uses the older "namespaced" API (`firebase.firestore().collection(...).doc(...)`), and its snapshots have `exists` as a property, not a method.

The fonts come in both WOFF2 and WOFF, because iOS 9 can only read WOFF.
