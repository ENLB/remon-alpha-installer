# Remon 0.2.29

This in-place update repairs speech entry in Remon Main.

- Dictate now launches Android TV's public `RECOGNIZE_SPEECH` flow instead of merely opening the
  keyboard and telling the user to press another microphone button.
- The reference Google TV Streamer routes remote-microphone audio through its registered TV voice
  input. Remon targets that installed provider directly, avoiding Android's provider chooser.
- The recognised transcript is returned to Remon's input field for review before Send.
- If TV speech input is unavailable, Remon reports that and falls back to the keyboard.
- Global Assistant selection, keyboard settings, existing history, downloaded model and application
  preferences are not changed.

## Verification

- 76 unit tests, Android lint and release lint pass.
- Production signing verification passes with the established release certificate.
- Installed as an in-place update on DTV with the original data directory and first-install time.
- Dictate opened `com.google.android.katniss` TV VoiceInputActivity directly.
- Android reported an active `VOICE_RECOGNITION` capture at 16 kHz PCM with `silenced:false`.

Spoken-word accuracy and accent handling remain dependent on the installed Google TV speech stack.
