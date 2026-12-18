Use **Settings → About → Version** to find the version and build installed on your device. The app and its online services have separate source downloads.

## Find the source for your version

| What you need | Where to find it |
| --- | --- |
| Android 3.0.1 build 169 | [Complete source package](https://raw.githubusercontent.com/jojodogm-ctrl/emufii/main/releases/v3.0.1/Emufii-3.0.1-169-sources.zip) |
| Android 3.0.0 build 168 | [Complete source package](https://raw.githubusercontent.com/jojodogm-ctrl/emufii/main/releases/v3.0.0/Emufii-3.0.0-168-sources.zip) |
| The coordinator and relay you connect to | **Settings → About → Online services source code** |
| The notices and written offer in build 169 | **Settings → About → Credits → Licences and source code** |

Find the matching package in the [versioned source archives](https://github.com/jojodogm-ctrl/emufii/tree/main/releases). The source link in build 168 still points to the old location. For that build, use [Emufii-3.0.0-168-sources.zip](https://raw.githubusercontent.com/jojodogm-ctrl/emufii/main/releases/v3.0.0/Emufii-3.0.0-168-sources.zip) to get the app, native engines and build instructions.

## Build from source

Start with the [Android project and build instructions](https://github.com/jojodogm-ctrl/emufii/blob/main/android-3.0/README.md). For an exact release build, use the matching source package. Read `README.md` and `SOURCE-INDEX.md` inside it for verification, rebuilding with your changes and signing a personal build.

| Component | Archive in the app source package |
| --- | --- |
| Android app and DS room interface | `android-project.tar.gz` |
| Leap wireless engine | `gold-source.tar.gz` |
| Standard DS multiplayer | `silver-v2-source.tar.gz` |
| Racing engine | `kart-source.tar.gz` |

The [online services download](https://coord.emufii.xyz/source) contains its own manifest and setup guide.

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
