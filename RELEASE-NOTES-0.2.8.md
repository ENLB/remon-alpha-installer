# Remon 0.2.8

- Adds signed in-app update discovery and installation.
- Verifies release size, SHA-256 and the existing Remon production certificate before installation.
- Preserves local history, preferences and the separately downloaded model during upgrades.
- Removes microphone and usage-history permissions from the portable build.
- Retains only Internet access and the user-authorised package-installer permission.
- Keeps Google TV keyboard dictation as the supported speech input path.
- Improves build verification and resolves all blocking Android lint findings.

The initial sideload can still be screened by Google Play Protect. Remon does not disable or bypass
device protection. Android requires the user to explicitly trust Remon as an unknown-app source once;
every later update still requires confirmation.
