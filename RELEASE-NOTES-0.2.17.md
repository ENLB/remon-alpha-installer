# Remon 0.2.17

- Improves natural-language app launching with polite phrasing, conservative typo correction and
  installed-package-aware resolution.
- Adds verified OpenTV channel routing and improves SmartTube launch handling.
- Adds separate private failure diagnostics with bounded storage, redaction, explicit review and
  scrubbed local export. Detailed utterance capture remains off by default.
- Adds a signed in-app updater that verifies SHA-256, package ID, versionCode and signing identity
  before handing the APK to Android's user-confirmed installer.
- Adds optional encrypted QR phone input for private BingeCat configuration. The TV endpoint is
  short-lived and LAN-bound; encrypted values require explicit approval on the TV.
- Removes the earlier bundled testing-profile fallback. Existing DTV configuration was migrated to
  device-private preferences before upgrade and ordinary upgrades preserve per-device settings.

Physical DTV testing confirmed an in-place upgrade, retained conversation and BingeCat state,
SmartTube launching, OpenTV channel selection, diagnostics, and the corrected QR screen. Android
still requires the user to approve sideloaded installation and the companion must be installed on
the phone for encrypted private entry.
