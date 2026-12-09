# Remon 0.2.27 public testing release

## Delivered

- Persists a bounded, versioned canonical result snapshot shared by Ask Remon and Remon Quick.
- Supports conversational filtering and ordinal follow-ups without losing the active title list.
- Carries a selected title into honest provider-availability and supported Stremio actions.
- Routes ordinary unmatched questions to the existing local model when installed, while preserving
  deterministic fast paths for app, media and OpenTV commands.
- Adds visible turn cancellation and prevents a cancelled coroutine from dispatching a late action.
- Preserves history, BingeCat configuration, preferences, downloaded model and package identities.
- Fixes clipping of the Updates & settings action on the tested 1080p Google TV layout.

## Verified evidence

- Main `app.remon.tv`: version code 28, version 0.2.27.
- Quick `app.remon.quick`: version code 22, version 0.2.27.
- Phone `app.remon.phone`: version code 11, version 0.2.27.
- Unit tests, Android lint, release lint, production signing and signed in-place DTV upgrade passed.
- DTV retained its original first-install timestamp and launched the new main activity without a
  crash or ANR in the inspected log window.

## Known limitations

- BingeCat semantic similarity requires a valid per-device private manifest and a responsive
  service. The DTV live probe returned no matches and Remon reported that honestly.
- A dispatched third-party intent is not described as confirmed playback without independent app
  evidence.
- Physical owner checks for voice, remote star invocation, Phone QR, third-party playback, current
  guide coverage and broader multi-turn quality remain pending.
- This release advances the assistant vertical slice but does not claim all inherited requirements
  or every requested domain journey are complete.
