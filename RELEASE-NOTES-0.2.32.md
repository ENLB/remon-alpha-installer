# Remon 0.2.32 — voice-verified local-model activation release

- Preserves the owner-confirmed Google TV LatinIME speech route in Main and Remon Quick.
- Activates `orcarouter/LFM3-1.7B-abliterated:mix-4bit` as the separately downloaded local default.
- Verifies the exact 1,099,360,736-byte model by SHA-256 before setup accepts it.
- Repairs LFM3 direct-answer framing while retaining the embedded chat template and correct BOS handling.
- Retains the previous Qwen model on-device as a non-destructive rollback artifact.
- Adds bounded Wikipedia search/summary fallback with source links and retrieval timestamps when the
  existing DuckDuckGo instant-answer source returns no useful result.
- Preserves package identities, signing identity, application data, history, preferences and models.

## DTV evidence

The production-signed Main APK upgraded in place from code 32 to 33. The original first-install time
and both GGUF files were retained. A real 32-bit ARMv7 release-runtime smoke produced the exact answer
`REMON DTV INFERENCE VERIFIED`, loaded the selected model in 2.18 seconds, decoded at 0.91 tokens/s,
peaked near 1.20 GB RSS and unloaded cleanly. This speed limitation is disclosed: it is useful as a
bounded local fallback, not equivalent to a cloud assistant.

The complete JVM test suite, release lint, all three production assemblies, regression contract and
APK signature verification passed. Broader held-out intelligence, reboot, thermal, Arabic and
provider-playback acceptance remain ongoing and are not represented as passing here.
