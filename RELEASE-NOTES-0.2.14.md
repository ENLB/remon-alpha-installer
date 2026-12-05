# Remon 0.2.14

## Improvements

- Adds BingeCat discovery, AI recommendation catalogues and natural-language recommendation search.
- Keeps personal BingeCat profile links in private device storage rather than the public APK.
- Routes BingeCat titles to the exact IMDb-backed Stremio detail/provider screen.
- Replaces the engineering-style launcher with a restrained image-led television interface.
- Adds Browse directly below recommendations with Movies, TV Shows, Sports and Music.
- Moves Updates, setup, Android settings, Home selection, BingeCat and Google TV Home into a
  dedicated top-right settings menu.
- Preserves the downloaded model, setup, history and application preferences during upgrade.

## Verified on DTV

- Signed in-place upgrade reported version `0.2.14` and version code `15`.
- The launcher rendered BingeCat artwork, Browse and installed application icons at 1080p.
- The top-right menu opened the settings hub and exposed every expected destination.
- All sampled BingeCat recommendations carried Stremio-compatible IMDb identifiers.
- Unit tests, Remon/Remon Quick assemblies, release signing and Android release lint passed.

## Platform limitations

- Google TV retains final control over the default Home application; Google TV Home is never disabled.
- Sports and Music use Remon's installed-app-aware assistant because providers expose different search
  and playback interfaces; Remon does not claim a provider action succeeded without evidence.
