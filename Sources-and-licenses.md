Use **Settings → About → Version** to find the version and build installed on your device. The app and its online services have separate source downloads.

## Find the source for your version

| What you need | In Emufii |
| --- | --- |
| The Android app | **Settings → About**, then the app source link |
| The coordinator and relay you connect to | **Settings → About → Online services source code** |
| The 51 notices and written offer in build 168 | **Settings → About → Credits → Licences and source code** |

On [Releases](https://github.com/jojodogm-ctrl/emufii/releases), choose the matching version and look under **Assets** for the named source package beside the APK. For [3.0.0 build 168](https://github.com/jojodogm-ctrl/emufii/releases/tag/v3.0.0), that file is `Emufii-3.0.0-168-sources.zip`. GitHub’s automatic archives can contain a different selection of files.

## Build from source

Start with the [Android project and build instructions](https://github.com/jojodogm-ctrl/emufii/blob/main/android-3.0/README.md). For an exact release build, use the matching source package. Read `README.md` and `SOURCE-INDEX.md` inside it for verification, rebuilding with your changes and signing a personal build.

| Component | Archive in the app source package |
| --- | --- |
| Android app and DS room interface | `android-project.tar.gz` |
| Leap wireless engine | `gold-source.tar.gz` |
| Standard DS multiplayer | `silver-v2-source.tar.gz` |
| Racing engine | `kart-source.tar.gz` |

The online services download contains its own manifest and setup guide.

## Written source offer

For a copy, email [contact@emufii.com](mailto:contact@emufii.com) with your version and build number. Downloads are free for at least three years after the last distribution of that version. See the [written offer and distribution notices](https://github.com/jojodogm-ctrl/emufii/blob/main/docs/android-distribution-notices.md#source-and-redistribution).

## Licenses

Copyright © 2026 Emufii contributors. Emufii uses the [GNU Affero General Public License, version 3](https://github.com/jojodogm-ctrl/emufii/blob/main/LICENSE). Versions through 1.10.8 retain the Apache License, version 2.0. Third-party projects retain their own terms.

## Find a specific credit

- [Contributors](https://github.com/jojodogm-ctrl/emufii#credits) lists the people behind Emufii’s multiplayer, library and desktop work.
- [Emulation and audio](https://github.com/jojodogm-ctrl/emufii/blob/main/docs/android-distribution-notices.md#emulation-and-audio) covers the DS engines, retro consoles, disc readers and sound.
- [Network, graphics and interface](https://github.com/jojodogm-ctrl/emufii/blob/main/docs/android-distribution-notices.md#network-graphics-and-interface) covers connections, rendering and interface libraries.
- [Media and data](https://github.com/jojodogm-ctrl/emufii/blob/main/docs/android-distribution-notices.md#media-and-data) covers the manual reader, models, fonts and game catalogue.

The credits in the app include the license texts for offline reading.
