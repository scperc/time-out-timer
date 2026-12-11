# Third-party files

These files are copied here so the timer keeps working even if the sites they came from change.

| File | Source | Version | License |
|---|---|---|---|
| firebase-app.js, firebase-firestore.js | Firebase JS SDK (npm package `firebase`), browser builds | 13.5.0 | Apache-2.0 |
| qrcode.mjs | qrcode-generator by Kazuhiko Arase (npm package `qrcode-generator`) | 2.0.4 | MIT |
| fonts/fredoka-*.woff2 | Fredoka (npm package `@fontsource/fredoka`) | 5.3.1 | SIL Open Font License 1.1 |
| fonts/nunito-*.woff2 | Nunito (npm package `@fontsource/nunito`) | 5.3.1 | SIL Open Font License 1.1 |

Changes made: in firebase-firestore.js, the import of firebase-app.js points to the local copy instead of www.gstatic.com, and the source map comments were removed from both Firebase files.
