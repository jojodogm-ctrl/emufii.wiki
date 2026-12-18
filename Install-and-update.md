Emufii 3.0 runs on **ARM64 phones and handhelds** with **Android 12 or later** (API 31+, `arm64-v8a`). For [built-in DS multiplayer](https://github.com/jojodogm-ctrl/emufii/wiki/DS), use **Android 13 or later** (API 33+) on every device.

[First installation](#first-installation) · [Update](#update-emufii) · [Update failed](#the-update-fails) · [Verify the APK](#check-the-apk-signature)

## First installation

1. Open the [latest Emufii release](https://github.com/jojodogm-ctrl/emufii/releases/latest). Under **Assets**, download the file ending in `.apk`. The source archives are for developers.
2. Open the APK and choose **Install**. If Android asks to let your browser or file manager install apps, check that you downloaded the APK from the Emufii release page before granting access.
3. For multiplayer, select **With Emufii Online → Continue as a guest**. If you choose **Offline**, you can enable **Settings → Emufii Online** later.
4. Choose **Pick the folder**, select the folder with your own games and keep the consoles you use enabled. Emufii scans subfolders as you finish setup.
5. Find a cover in the library. Press and hold it or highlight it and press <kbd>Y</kbd>. Check [which consoles need another emulator](https://github.com/jojodogm-ctrl/emufii/wiki/Consoles#what-do-i-need-to-install) before you [invite someone](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends).

If no covers appear, [check the folder and rescan](https://github.com/jojodogm-ctrl/emufii/wiki/Game-library#my-game-is-missing).

## Update Emufii

Back up your saves and keep the current app installed. Check **Settings → About → Version** to pick the right update path.

| Installed version | How to update |
| --- | --- |
| 2.0.2 or 2.0.3 | Download the APK from [Releases](https://github.com/jojodogm-ctrl/emufii/releases/latest) and open it manually. |
| 2.0.4 or later | Use the in-app update when offered, or open the official APK manually. |

Choose **Update** in Android. Reopen Emufii, check the version again and make sure your library is there.

## The update fails

**Keep your installation and its data.** Clearing storage or uninstalling can erase local progress.

1. Compare the installed version with the one you downloaded. Android can reject a downgrade.
2. Download a fresh copy from the release page. If Android offers to install a second app, check whether you have a separate test edition.
3. If the update still fails, [send both version numbers and the exact message](https://github.com/jojodogm-ctrl/emufii/wiki/Troubleshooting#ask-for-help).

## Check the APK signature

You can check the download on a computer with the [Android SDK Build Tools](https://developer.android.com/tools/apksigner). Open a terminal in the download folder and substitute your APK’s filename.

```sh
apksigner verify --print-certs Emufii-3.0.0-168.apk
```

For Emufii 3.0.0 build 168, verification should succeed and **Signer #1 certificate SHA-256 digest** should match this value.

```text
21ef2dd611e0965a708f61f60077de97d40d59fd562f1dc5f6ef6c87775e81d5
```

The APK’s file checksum changes with each build. Compare the certificate line above when checking the signer. If verification fails or the signer differs, stop before installing.
