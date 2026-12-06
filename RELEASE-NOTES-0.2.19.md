# Remon 0.2.19 testing release

## Delivered

- Remon now opens directly into its Home as an ordinary TV application after existing setup gates.
- Movies and TV Shows have substantial BingeCat/Cinemeta-backed categories, scoped search and
  dedicated paged category grids.
- Sports displays sourced event/competition/status information with Australia/Sydney start times;
  it does not treat an installed provider as subscription entitlement.
- Music provides Arabic originals and English/transliterated labels across artists, albums, songs,
  playlists, concerts, radio, music TV and preserved favourites.
- Apps & providers reports the exact installed package/version and only the strongest evidenced
  launch/search/detail operation. App opening or a playback request is never called confirmed play.
- Existing BingeCat configuration, updater, phone pairing, diagnostics, application preferences,
  history, signing identity and downloaded model are preserved by an in-place update.

## Actual DTV capability evidence

- OpenTV 0.13.21: versioned channel request retained; picture/sound owner-pending.
- Stremio 1.11.0: launch, exported search and documented detail URI.
- SmartTube 32.38: launch, exported search and YouTube URI handling.
- SportzX 3.2, Netfly 3.0.6 and G-Sports/GeeSports 10.5.11: reliable launch fallback only.
- Kayo and AK47Sports were not installed on the tested DTV and are not represented as available.

## Owner testing still required

Confirm normal remote navigation/readability, provider result screens, real OpenTV picture and sound,
phone QR pairing, and entitlement-dependent playback. This release does not claim universal direct
playback in third-party applications.
