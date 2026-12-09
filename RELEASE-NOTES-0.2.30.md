# Remon 0.2.30 — voice regression repair test release

This in-place testing update restores the voice-input mechanism from the owner-identified
known-good 0.2.24 release while retaining all later Remon features and data.

- Recovered and compared the complete 0.2.24–0.2.29 release sources and APKs.
- Confirmed that 0.2.25 and 0.2.26 did not alter the chat field, focus, Android input connection,
  keyboard invocation, or manifest used by 0.2.24.
- Identified the direct Katniss `RecognizerIntent` introduced in 0.2.29 as the first replacement of
  the known-good keyboard-dictation route.
- Removed that experimental direct-recognizer implementation.
- Restored the 0.2.24 mechanism: focus Remon's real `EditText`, attach Android's input connection,
  and open the Google TV keyboard so its microphone can insert recognised text normally.
- Preserved conversation history, downloaded model, settings, application identity, production
  signer, Quick/Phone compatibility, and all post-0.2.24 features.

## Verification

- Unit tests, Android lint, release lint, and all release builds pass.
- REA independently recovered the same keyboard mechanism from the shipped 0.2.24 APK.
- Installed over 0.2.29 on DTV without uninstalling; first-install time, data directory, and visible
  conversation history remained intact.
- DTV reports Google TV LatinIME visible with Remon ChatActivity as the focused IME target.

The owner requested publication for testing on another Streamer. Physical remote-microphone speech
recognition on that second device is therefore an explicit acceptance test, not a claimed release
PASS.
