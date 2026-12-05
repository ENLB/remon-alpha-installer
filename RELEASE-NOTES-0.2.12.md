# Remon 0.2.12

- Adds a thick cyan focus outline, scale feedback and navigation sound across setup, model setup, Remon Home, Chat controls and updates.
- Downloads and verifies the local model before onboarding, then continues exactly once.
- Prevents setup from reopening after model verification or appearing behind Chat.
- Finishes setup at Remon Home and explains Android's Home-app chooser clearly.
- Removes nonfunctional Assistant, Usage Access, Permissions and Accessibility setup links.
- Explains the official Google TV star-button workflow without promising a hidden second launcher entry.
- Scans apps contextually: media controls appear only for verified routes; utilities remain launch-only.
- Adds clear Home, Google TV fallback, setup and update controls.
- Fixes external apps being stacked over the Remon Home task.
- Handles broader natural recommendation language, including “any movies you'd watch” and “popular movies right now”.
- Adds a typed OpenTV channel-playback handoff, verified on DTV with ABC News, when used with a compatible OpenTV build.
- Preserves onboarding state, app preferences, conversation history and the separately downloaded 944 MB model during an in-place update.

The APK still requests only Internet permission. Direct remote-microphone capture remains firmware-dependent; Google keyboard dictation is the reliable fallback.
