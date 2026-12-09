# Remon 0.2.22 public testing release

## Delivered

- Repairs Remon Phone's camera-scan return path and keeps approval/rejection bound to the same
  authenticated, short-lived local pairing session.
- Shows multiple truthful installed-provider choices on content details without claiming
  subscription entitlement or completed playback.
- Adds consistent Home, Movies, TV Shows, Sports, Music, Live TV, Apps, Settings and Ask Remon
  navigation using a shared television design system.
- Adds a searchable XMLTV-backed Live TV guide with OpenTV channel requests. If the source has no
  current listings, Remon says so rather than inventing programmes.
- Adds opt-in, reversible accessibility button mapping for eligible physical keys. Protected
  Home/Back/D-pad/power/volume/media controls are never intercepted.
- Preserves existing setup, BingeCat configuration, history, preferences and the separately
  downloaded local model through the signed in-place update.

## Verified release evidence

- Main package `app.remon.tv`: version code 23, version 0.2.22.
- Quick package `app.remon.quick`: version code 17, version 0.2.22.
- Phone package `app.remon.phone`: version code 6, version 0.2.22.
- Unit tests, Android lint, release lint, production signing, in-place DTV upgrade and reboot passed.
- Existing first-install timestamp and BingeCat-backed Home content remained present after upgrade.

## Owner testing still required

Physical phone QR scanning/approval, remote-key compatibility, OpenTV picture and sound, and
third-party entitlement-dependent playback remain owner-test pending. The published XMLTV source
was reachable but its data ended on 1 December 2026 during QA, so current guide results will remain
empty until that upstream feed refreshes. These limitations are shown honestly in the app.
