# Remon 0.2.31 — model and microphone test release

This in-place testing release restores the exact voice-input route used by Remon 0.2.17 and adds
the verified native foundation for evaluating the selected LFM3-1.7B candidate without replacing
the existing production model.

- Recovered the complete 0.2.17 source and APK and compared its Chat, Quick, editor, input-method,
  audio and voice-service paths against the current application.
- Restored the exact 0.2.17 microphone route: Remon's real editor retains focus and Google TV's
  LatinIME owns remote-microphone capture and transcript insertion.
- Removed the superseded experimental recognition-activity path from Chat and Quick.
- Added embedded model chat-template handling to the native runtime and prevented duplicate BOS
  insertion for compatible GGUF models.
- Raised the bounded native benchmark context ceiling to 2,048 tokens for controlled device tests.
- Preserved application identities, production signing, local history, settings, downloaded model,
  BingeCat configuration and all later Remon functionality.

## Verification

- Debug unit tests, all three production release assemblies, Android release lint and signature
  verification passed.
- Main installed over the existing DTV copy without uninstalling or clearing application data.
- After selecting Dictate, DTV reported Google TV LatinIME active with `mInputShown=true` and
  Remon's editor as the served and next-served input view.
- The exact LFM3 candidate was independently inspected and staged beside the rollback model. It can
  load, generate and unload in DTV's real 32-bit process, but it has not replaced the production
  model because interactive-speed and quality gates remain open.

Physical remote speech and transcript insertion remain an explicit owner acceptance test. This
release does not claim a microphone PASS until that spoken test succeeds.
