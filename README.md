<p align="center"><img src="assets/banner.svg" alt="Runic" width="480"></p>

# Runic releases

Signed release builds of **Runic** for Android TV, Google TV and Android phones. About Runic: **https://odinhex.github.io/RunicPlayer/**

## Install

1. Download the APK for your device from the latest [release](../../releases). Each works on both TV and phone:

   | File | For |
   | --- | --- |
   | `runic-<version>-arm64-v8a.apk` | Most TV boxes, Google TV devices and phones (64-bit ARM) |
   | `runic-<version>-armeabi-v7a.apk` | Older or low-cost 32-bit ARM devices |
   | `runic-<version>-x86_64.apk` | Emulators and x86 devices |
   | `runic-<version>.apk` | Any device (larger download) |

   Not sure which one? Use `arm64-v8a`. If it won't install, use the universal `runic-<version>.apk`. The in-app updater picks the right file by itself.
2. Install it:
   - **TV:** open the APK with a downloader or file manager app, and allow it to install unknown apps when asked.
   - **From a computer:** `adb install runic-<version>.apk`
   - **Phone:** open the downloaded APK and allow your browser or file manager to install unknown apps.

## Updates

Runic checks this repository for new versions and installs them itself (Settings › About & updates).

- **Stable** gets full releases. **Beta** also gets pre-releases (versions ending in `-beta.N`).
- The first in-app update asks you to let Runic install apps; this is needed once.
- To update by hand, install the newer APK over the old one. Your settings are kept.

## Verify a download

Each APK has a matching `.sha256` file:

```
shasum -a 256 -c runic-<version>.apk.sha256
```

Every release is signed with the same key, so Android only accepts updates that genuinely come from Runic.

Each release also carries its source as `runic-<version>-source.tar.gz`.

## Legal

Runic is a media player. It hosts, stores, provides and sells no films, shows, channels or other content, and has no partners who do. Everything you watch comes from servers, playlists and services that you add. You're responsible for having the right to watch what you add. Runic isn't affiliated with or endorsed by any of the services it works with; their names and logos belong to their owners.

[Legal notice](https://odinhex.github.io/RunicPlayer/legal.html) · [Privacy notice](https://odinhex.github.io/RunicPlayer/legal.html#privacy) · [Report a problem](../../issues) (issues are public: leave out addresses and passwords)
