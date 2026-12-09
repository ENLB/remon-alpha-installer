# Remon 0.2.28

This is an in-place testing update for Remon Main, Remon Quick and Remon Phone.

## Delivered

- Builds the app inventory from both TV and ordinary launcher activities, then augments it only
  with verified known packages that are actually installed.
- Recognises verified aliases for OpenTV, Stremio, SmartTube, Metrolist, SportzX, NETFLY and Kayo.
- Prevents the installed Internet Browser and NETFLY packages from being misreported as sports apps.
- Adds source-attributed current-information answers with a retrieval timestamp and an honest
  unavailable response instead of guessing.
- Routes Metrolist autoplay through its public exported MediaBrowser service and standard Android
  media-session API.
- Preserves the 0.2.27 conversation context, cancellation, recommendations and provider routing.

## Verified

- 76 local unit tests pass.
- Android lint and release lint pass.
- Main, Quick and Phone production APK signatures verify with the established release identity.
- Main and Quick install as in-place upgrades on the reference Google TV Streamer while preserving
  their original first-install timestamps and data directories.
- Remon Home launches on the reference streamer in approximately 733 ms with no fatal exception.

## Honest limitations / owner acceptance

- Kayo, AK47Sports and G-Sports were not installed on the reference DTV during this audit, so no
  physical playback claim is made for them. SportzX was present.
- Metrolist's public media-session request is implemented; audible playback selection still needs
  owner acceptance because catalogue availability and the chosen result are controlled by Metrolist.
- Current lookup is deliberately bounded. If its configured public source has no answer, Remon says
  so rather than fabricating live facts.
- Google TV remote-button delivery and microphone behaviour remain device/firmware dependent.
