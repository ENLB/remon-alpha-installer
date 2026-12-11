# Remon 0.2.34 — interim technical handover release

This is the preserved 0.2.34 engineering handover build. It is published so miniGP can continue from the exact working implementation; it is not a claim that the wider Remon product programme or its acceptance catalogue is complete.

## Preserved implementation

- Remon Home (`app.remon.tv`, version code 35) is byte-for-byte identical to the APK extracted from DTV after the owner physically confirmed working Google TV keyboard voice dictation.
- Remon Quick (`app.remon.quick`, version code 29) and Remon Phone (`app.remon.phone`, version code 18) are production-signed 0.2.34 companions built from the corresponding preserved source.
- Package identities and the established production certificate are unchanged, so supported installations upgrade in place and retain application data.
- The default local model remains Huihui Qwen3.5-0.8B Abliterated Q4_K_M. The model is acquired separately and is not bundled in these APKs.

## Voice dictation

The working path deliberately remains the proven editor/IME path: Remon's focused text editor requests the Google TV soft keyboard, and the Google TV IME owns remote microphone capture and transcript insertion. Remon does not replace that path with an experimental recorder.

The owner confirmed keyboard dictation on the installed Home build. A physical remote/microphone test is still device-dependent and cannot be established by APK signature or automated tests alone.

## Verification and limitations

- Main APK SHA-256: `850b54567730aa47b4c07180b465581a8232e8f10ab4b99904f7e71b9ebaa024`
- Quick APK SHA-256: `c440aa3d8ccf50983a2d27344c32b1d7f8213da9ff3d0b470801974267fa4928`
- Phone APK SHA-256: `a6c5680511345714c0edac6cda91cd26a8b09acd8743c4a07827bfeafa03b09ef`
- Signing certificate SHA-256: `4e22264e8873e1f81f806b9ab818aafb397fb750a4535b0987e377e0f1810d33`
- Source commit: `1e550e51139c8038d31cabae3dccae93781f006b`

The Phone package installed on the reference DTV when it was archived was still 0.2.33/version code 17. That exact installed APK is preserved in the private technical handover, while this public release supplies the compatible 0.2.34/version code 18 upgrade.

