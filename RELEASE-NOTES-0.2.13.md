# Remon 0.2.13

## Improvements

- Replaces the horizontally scrolling launcher shelf with a vertically scrolling seven-column grid
  populated with installed applications' real icons.
- Separates Ask Remon, Movies and TV Shows and adds a content-first discovery row.
- Adds natural-language refinement directly inside movie and TV recommendation screens.
- Improves “similar to” results using overlapping genres, rating and release era.
- Supports additional direct phrases including `put on`, `switch to` and `watch`.
- Normalises conversational OpenTV requests such as “a comedy channel”.
- Gives both Remon and Remon Quick a visible TV banner/icon.
- Verifies the selected Home application after returning from Android Settings.
- Detects the separately installed Remon Quick companion and gives accurate star-button guidance.

## Verified on DTV

- In-place upgrade from 0.2.12 preserved the 944,164,384-byte local model and setup data.
- `put on Triton Poker on OpenTV` started Triton Poker.
- `put on a comedy channel on Open TV` started Comedy Central Latin America.
- Remon Quick 0.2.13 forwarded to the compact prompt in the main Remon installation.
- 48 unit tests, release builds and Android lint completed successfully.

## Platform limitations

- Google TV controls which Home application ultimately wins; Remon does not disable Google TV Home.
- Apps without a public search, playback or deep-link interface remain launch-only until a reliable
  supported adapter is available.
