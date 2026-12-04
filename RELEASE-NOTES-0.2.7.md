# Remon 0.2.7

- Production-signed portable package with ARMv7 and ARM64 support.
- One main APK exposes both Remon and Remon Quick launcher entries.
- Guided first-run setup scans installed apps and offers only capability-appropriate preferences.
- The verified local AI model is downloaded separately and stored privately on the device.
- Added bounded local conversational fallback; generated text cannot execute device actions.
- Deterministic TV commands remain authoritative.
- Preserves Google TV Home as the recovery launcher.

Known limitations:

- Existing 0.2.6-alpha packages use different identifiers and signatures and do not upgrade in place.
- Local model download is approximately 944 MB.
- Direct remote-microphone capture is device-dependent; Google TV keyboard dictation is supported.
- Local inference on the Google TV Streamer's 32-bit compatibility process is functional but slow.
