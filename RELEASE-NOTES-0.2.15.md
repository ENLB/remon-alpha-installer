# Remon 0.2.15

This update concentrates on responsiveness, Remon Quick reliability and a more cinematic television
interface.

- Adds a visible, remote-focusable **Send** action to Remon Quick and keeps the full composer inside
  the TV safe area.
- Stops loading and unloading the 944 MB offline model for every unmatched request. App control and
  entertainment discovery use immediate deterministic routes; say `ask local AI …` when the slower
  offline model is specifically wanted.
- Recognises broader discovery language including “what should I watch?”, “recommend me something”
  and “surprise me”.
- Unifies Home, chat and Quick around a dark, artwork-led cinematic visual system with clear focus.
- Accepts either a complete private BingeCat manifest or its UUID connection key and reports the real
  per-device connection state.
- Improves companion-package validation and setup detection.

The update installs in place. Conversation history, preferences, downloaded local model and private
BingeCat configuration remain in app storage and are not replaced.
