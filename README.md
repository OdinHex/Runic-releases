<p align="center"><img src="assets/banner.svg" alt="Runic" width="480"></p>

# Runic releases

Signed release builds of **Runic** for Android TV, Google TV and Android phones. About Runic: **https://odinhex.github.io/Runic-Media/**

## Install

1. Download the latest `runic-<version>.apk` from [Releases](../../releases). The same APK works on TV and phone.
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

This repository only hosts builds; it contains no source code.
