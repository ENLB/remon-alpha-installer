# Remon 0.2.18 testing release

This testing release preserves the existing signing identity, application data, downloaded local
model, histories and settings.

## Delivered

- Supported Android Home-role request, verification, Home test and explicit Google TV Home recovery.
- Versioned OpenTV channel-command envelope designed to reach an already-running OpenTV activity.
- Secure Remon Phone QR parsing with private-LAN validation, EC public-key validation and a reusable
  launcher help screen.
- Shared BingeCat discovery client across Movies and TV Shows.
- First-class bilingual Music browsing with favourites, music TV, artists, playlists and concerts.
- Component-specific signed updater flow for Remon, Remon Quick and Remon Phone.
- Production-signed in-place upgrade verified on DTV with the downloaded local model preserved.

## Owner acceptance still required

- Confirm Remon in Android's Home-choice dialog and verify the physical Home-button/recovery flow.
- Scan and approve a Remon Phone QR code on a physical phone.
- Confirm picture and sound after foreground OpenTV channel changes.
- Exercise BingeCat and Music routes against the owner's preferred installed applications and network.

Android remains responsible for sideload and update confirmation. No model checkpoint was promoted:
the available fine-tuned candidates did not beat the retained production model on held-out tests.
