# Remon 0.2.9

- Removes `REQUEST_INSTALL_PACKAGES` from the portable APK.
- Retains only the Internet permission required for recommendations, model setup and update checks.
- Changes the update flow to open Remon's official GitHub release page rather than installing APKs.
- Preserves the production package and signing identity for in-place upgrades.
- Preserves local history, preferences and the separately downloaded local model.
- Includes both the full Remon launcher and Remon Quick launcher in the main APK.
- Passes unit tests, release lint, signature verification and an in-place DTV installation test.

This release deliberately does not disable or bypass Google Play Protect. Removing the package-install
permission reduces the APK's sensitive sideload surface, but Google controls the final screening result.
