# Remon for Google TV

This repository distributes the signed Remon Android TV release.

## Current release

- Version: `0.2.34` (interim technical handover release)
- Main package: `app.remon.tv`
- Optional standalone quick-overlay package: `app.remon.quick`
- Optional secure phone-input package: `app.remon.phone`
- Minimum Android version: Android 8.0 (API 26)
- Native ABIs: `armeabi-v7a`, `arm64-v8a`

The main APK includes both the full Remon chat launcher and the Remon Quick launcher. On first run,
Remon guides the user through app preferences and downloads its verified local model separately.
The model is not bundled in the APK. Typed commands and Google TV keyboard dictation work; direct
remote-microphone capture is not claimed operational on every device.

Version 0.2.11 makes the full Remon chat the primary TV launcher, keeps Remon Quick available for
the star-button/assistant shortcut, adds title-similarity recommendations, and improves visible
D-pad focus, navigation feedback and safe-screen layout in the recommendation library.

Version 0.2.13 replaces the horizontal launcher shelf with a vertical icon grid, separates Ask
Remon, Movies and TV Shows, adds in-screen recommendation refinement and improves title-similarity
ranking. It also expands natural OpenTV commands such as “put on Triton Poker” and “put on a comedy
channel”, verifies Home selection instead of assuming it worked, and publishes a matching standalone
Remon Quick package for the star-button shortcut.

Version 0.2.14 adds BingeCat-backed discovery and natural-language recommendation search, refreshes
the launcher with an image-led television layout, and places Movies, TV Shows, Sports and Music in a
dedicated Browse row. Updates and system shortcuts now live behind the top-right settings menu.
Private BingeCat profile links remain in per-device private storage and are never bundled into the
public APK.

Version 0.2.15 repairs Remon Quick with an explicit remote-focusable Send action and clearer failure
handling. Ordinary controls and entertainment requests now avoid repeatedly loading the large local
model, making chat materially faster; the slower offline model remains available through an explicit
`ask local AI` request. The dark, artwork-led launcher, chat and quick prompt now share one cinematic
TV visual system, and broader phrases such as “what should I watch?” route directly to discovery.

Version 0.2.16 fixes the Quick companion's false “main app missing” report, replaces endless
horizontal search results with a four-column vertical grid, expands natural polite discovery and
playback phrasing, and sends complete discovery prompts to BingeCat-assisted search. The Updates
screen now opens the stable latest APK directly instead of relying on a potentially cached Downloader
code.

Version 0.2.17 improves polite and typo-tolerant app commands, verifies SmartTube and OpenTV
channel routing on a Google TV Streamer, adds private scrubbed failure diagnostics, and introduces
signed in-app APK verification before Android shows its installation confirmation. It also adds an
optional encrypted Remon Phone companion for entering private BingeCat configuration through a
short-lived local QR session with explicit approval on the TV. Existing per-device configuration,
history, downloaded models and BingeCat settings are retained by an in-place update.

Version 0.2.18 adds supported and reversible Android Home-role setup, versioned foreground OpenTV
channel commands, reusable encrypted Remon Phone pairing, a shared BingeCat discovery path for
Movies and TV Shows, and a first-class bilingual Music section with channels, artists, playlists,
concerts and favourites. Update controls now resolve the intended Main, Quick or Phone APK and
continue into the verified installation flow.

Version 0.2.19 replaces shallow browse buttons with substantial Movies, TV Shows, Sports and Music
departments. It adds dedicated searchable categories, BingeCat/Cinemeta discovery, sourced live and
upcoming sports information in Sydney time, a readable bilingual music catalogue and a version-aware
installed-app capability screen. The ordinary TV entry now opens Remon Home unambiguously; the
separately signed Remon Quick package remains the compact overlay target.

Version 0.2.22 repairs the secure phone QR return and approval flow, adds truthful provider choices
to content details, introduces a shared department navigation system, and adds a searchable
XMLTV-backed Live TV guide that never fabricates schedules. It also includes optional reversible
remote-key mapping for keys Android actually delivers to accessibility services. The public guide
was stale during release QA, and physical phone/remote/provider playback checks remain explicitly
owner-test pending.

Version 0.2.27 adds a versioned, persistent conversation snapshot shared by Ask Remon and Remon
Quick. Similar-title results now retain canonical identity across follow-ups such as “only TV
shows”, “the second one”, “where can I watch it?” and “play it on Stremio”. Ordinary questions can
fall back to the on-device model, while deterministic app and channel commands remain on the fast
path. A visible Cancel action stops an active turn before late dispatch, and the chat settings action
no longer clips at the tested 1080p TV layout.

Version 0.2.28 adds an evidence-led application resolver that combines TV and ordinary Android
launchers and recognises verified aliases without inventing installed apps. Current-information
questions now use a bounded public source, show the source and retrieval time, and decline to guess
when no supported answer is available. Metrolist playback uses its exported Android MediaBrowser
service and a standard media-session play-from-search request rather than a guessed private route.
The release preserves the existing package identities, signing key, model, history and preferences.

Version 0.2.29 repairs Dictate on the reference Google TV Streamer. The control now launches the
installed TV voice-input activity through Android's public speech-recognition contract and returns
the recognised transcript to Remon's composer. It does not replace the global Assistant or disable
ordinary keyboard input. Device testing confirmed an active, unsilenced 16 kHz voice-recognition
recording from the TV speech stack.

Version 0.2.31 restores the exact Remon 0.2.17 focused-editor/Google TV LatinIME microphone route
in both Chat and Quick after later experimental voice paths failed owner testing. It also adds
embedded GGUF chat-template handling for controlled LFM3 candidate evaluation while retaining the
existing production model for rollback. Physical remote speech remains an explicit acceptance test.

Version 0.2.32 preserves that focused-editor voice route after owner-confirmed physical speech tests
in both Main and Quick, activates the separately downloaded OrcaRouter LFM3-1.7B Mix-4bit model as
Remon's local default, and repairs its direct-answer template so bounded responses are visible rather
than consumed by a thinking block. It also adds a Wikipedia-backed fallback for current-information
research when DuckDuckGo has no usable instant answer. The previous local model remains on-device for
rollback; neither model is bundled into the APK.

Version 0.2.34 preserves the owner-verified Google TV keyboard dictation path and the protected
local-model baseline for transfer to miniGP. It is an interim technical handover release, not a
claim that the full product programme is complete. Version 0.2.33 replaced the slow LFM3 default with the anonymously downloadable, digest-pinned
`Huihui-Qwen3.5-0.8B-abliterated.Q4_K_M` model. Downloads resume, verify the exact 527,503,840-byte
artifact and install atomically before activation. The accepted DTV baseline decoded at 3.43–3.51
tokens/second, and shorter production prompting reduces prefill without changing the deterministic
fast path for app and channel commands. A fresh side-by-side package test downloaded and verified the
model from empty storage, while an in-place production upgrade retained the installed model and data.
The established Google TV LatinIME microphone route is unchanged.

Stable latest-APK URL: `https://github.com/ENLB/remon-alpha-installer/releases/latest/download/remon.apk`

Stable Remon Quick URL: `https://github.com/ENLB/remon-alpha-installer/releases/latest/download/remon-quick.apk`

Stable Remon Phone URL: `https://github.com/ENLB/remon-alpha-installer/releases/latest/download/remon-phone.apk`

Existing `0.2.6-alpha` installations use a different package and debug signing identity, so Android
will install 0.2.7 alongside them rather than as an in-place upgrade. Do not uninstall the alpha
until any wanted local data has been migrated.

Release files and their SHA-256 checksums are published on the GitHub release page.

Remon checks its signed public release channel and opens the stable release download through the
system-supported installation flow; it does not silently install releases or request the package
installer permission. It does not request contacts,
location, account, storage, notification-listener or usage-history access.
