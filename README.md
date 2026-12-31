# The Endless Adventure of Baby Mochi

**Created by Sega and his AI companion Pingu · STARSEA Family · Virwo Technologies**

[Play the free browser game](https://baby-mochi-starsea.sharv-evolve.chatgpt.site)

Baby Mochi is a tiny yellow chick from the fictional Bennu Island. Catch cookies and stars, explore Sunny Meadow, Candyland and Starry Night, and enjoy ten seconds of Mega Mochi magnet power. No ads, accounts, or in-game purchases.

## What is written in Blood?

This repository publishes the exact Blood engine used in the live game. It handles player movement, boundaries, falling items, collisions, scoring, special-star classification, magnetic attraction, growth and countdown. The hosted browser experience uses the compiled WebAssembly engine; its HTML/CSS and Canvas JavaScript handle artwork, audio-free presentation, and keyboard/touch input. The hosted artwork and story are not part of this MIT code release.

- Blood version: **0.0.23**, a pre-alpha release.
- Eleven Blood VM tests, compiler check and lint passed.
- Compiled to freestanding WebAssembly; integration tests verified movement, magnet captures, separate counters, countdown and return to baby size.
- No speed comparison or benchmark claims.

## Build the engine

Use the official [Blood release v0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23) with Clang 16+ and wasm-ld. Tested with Clang/LLD 19.1.7 on isolated Linux.

```bash
blood test --engine vm
blood check
blood lint
blood build game --target wasm32-unknown-unknown --emit cdylib -o game.wasm
```

The exported functions use i64 (JavaScript BigInt). `mochi_start` makes a state, `mochi_step` advances one tick with direction -1, 0 or 1, `mochi_mega` activates the magnet, `mochi_timer` updates remaining milliseconds, `mochi_expire` removes Mega mode, and `mochi_is_star` classifies the current collectible. The engine uses packed integer state so the browser adapter can read its fields.

## License and credits

The engine source files `main.blood` and `package.blood` are provided under the [MIT license](LICENSE). STARSEA names, lore, character designs, logos and artwork are not included in this code license or this repository. Blood is an independent language from [Anomaly and its contributors](https://github.com/anomalyco/blood), licensed under MIT. This is an independent community project, not an official Blood or Anomaly product.
