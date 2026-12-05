# Remon 0.2.10

- Removes the notification-listener service from the portable build.
- Retains only the Internet permission required for recommendations, model setup and update checks.
- Does not request package installation, microphone, usage history, storage, location, contacts or accounts.
- Keeps Remon, Remon Quick, launcher support, local inference and application integrations.
- Keeps the 944 MB model as a separate, optional, SHA-256-verified first-run download.
- Preserves the production package and signing identity for in-place upgrades and local-data preservation.
- Passes unit tests, release lint, signature verification and an in-place DTV installation test.

Google Play Protect controls the final sideload verdict. This release removes the remaining advertised
sensitive-data access surface without disabling or bypassing Android security.
