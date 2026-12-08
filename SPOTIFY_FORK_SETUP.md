# Spotify-inspired Amperfy fork — setup

This fork customizes the **iPhone UI** of Amperfy while keeping the existing Ampache/Subsonic protocol and playback logic unchanged. It can connect to Mirasonic as before.

## What's in this branch

- iPhone dark navigation, Spotify-inspired green accent, Home-first tabs
- Dark Home / Search / Library, improved album/playlist art typography and spacing
- Rounded dark mini-player
- Artwork-aware Now Playing background fading toward dark
- GitHub Actions macOS 26 / Xcode 26 **unsigned** build

This is a first working UI styling pass, **not** a pixel-perfect Spotify clone.

## Build from Windows using GitHub Actions

1. Open **Actions** in this repository.
2. Select **Build Amperfy iOS (unsigned)**.
3. Look at the latest run for the branch `feature/spotify-style-ios-ci`. Workflow may be automatically triggered by commits.
4. Only when the workflow is **green**, download the `amperfy-ios-build` artifact.
5. The artifact includes `Amperfy-unsigned.ipa` and `ios-build.log`. The IPA cannot be installed on a physical iPhone until it's **signed** with an Apple development/distribution certificate and matching provisioning profile.
6. If signing and installation are done using AltStore/Sideloadly or equivalent, use only a trusted method; capabilities, entitlements and bundle identifier must be reconciled with the signing account. A free Apple ID generally entails an app refresh every 7 days, and availability may vary.

## Security / licensing

- Never upload private Apple signing keys, Apple ID passwords, or provisioning secrets to a public repository.
- Keep the original Amperfy app installed until the custom build works.
- Configure a different app bundle ID for side-by-side installation, and confirm URL schemes and keychain settings.
- Respect the upstream Amperfy **GPLv3** license.

## Next steps

- Review GitHub Actions result and fix any compilation errors.
- Complete Home quick-access filters / redesigned navigation and responsive artwork layouts.
- Validate Mirasonic streaming, search, playlists, queue, album view and offline playback on a real iPhone.
- Sign and install the app with your own Apple account.

This documentation does not claim that a build or signed device installation has already succeeded.
