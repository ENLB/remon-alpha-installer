# Remon 0.2.16

- Fixes Remon Quick incorrectly claiming the main app was missing because of Android package
  visibility.
- Replaces the endless horizontal recommendation rail with a four-column vertical TV grid.
- Sends complete recommendation prompts to BingeCat-assisted search and preloads the current testing
  profile for this testing release.
- Understands more ordinary polite commands and uses Stremio as the current default for app-free
  title playback requests.
- Makes the Updates action open the stable latest APK directly, avoiding numeric Downloader codes
  that may remain cached against an older release.

Both APKs use the existing production package IDs and signing identity. Installing over 0.2.15 keeps
the downloaded model, history, setup, preferences and per-device data.
