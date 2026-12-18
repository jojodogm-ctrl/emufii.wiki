**Can you see everyone’s name in the Emufii room?** If so, [check the in-game match](#the-match-is-missing-inside-the-game). If someone is missing, [check the connection](#the-room-will-not-connect) or find the message below.

## Find the message

| Message or symptom | First thing to try |
| --- | --- |
| **Update required** or the APK won’t install | Keep the current app installed and [check the update](https://github.com/jojodogm-ctrl/emufii/wiki/Install-and-update#the-update-fails). |
| **No games found** | [Select your folder and rescan](https://github.com/jojodogm-ctrl/emufii/wiki/Game-library#my-game-is-missing). |
| **Host** is missing | [Check the game card and online setting](#there-is-no-host-button). |
| **Nothing at this code** | Ask for the host’s current six-character code. Closing a room expires its code. A 12-character code [adds a friend](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends#add-a-friend). |
| **No open room** | Private rooms are unlisted. [Join directly with the code](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends#join-a-room). |
| **Your copy differs from the host’s** | Compare **Version** on both game cards. [Check DS editions](https://github.com/jojodogm-ctrl/emufii/wiki/DS#my-copy-doesnt-match). |
| **Waiting for everyone to choose a save** | On each device, choose a file or select **Play without a save**. |
| The 3DS relay room is unavailable | [Check whether everyone can use the VPN fallback](https://github.com/jojodogm-ctrl/emufii/wiki/3DS-and-NS#the-relay-room-is-unavailable). |
| PPSSPP setup or a PS2 network profile is missing | Check the [PPSSPP folder](https://github.com/jojodogm-ctrl/emufii/wiki/PSP-and-PS2#psp) or [ARMSX2 memory card folder](https://github.com/jojodogm-ctrl/emufii/wiki/PSP-and-PS2#ps2). |
| Accessibility is greyed out | [Review the permission and manual setup options](https://github.com/jojodogm-ctrl/emufii/wiki/Privacy-and-permissions#the-option-is-greyed-out). |
| The **Box** button is missing | [Check the system and WebView version](https://github.com/jojodogm-ctrl/emufii/wiki/Game-library#covers-and-pdf-manuals). |

## There is no Host button

1. Turn on **Settings → Emufii Online**.
2. Hold the game cover or press <kbd>Y</kbd>. Check **Version** and any message under the title.
3. [Find the multiplayer mode for your console](https://github.com/jojodogm-ctrl/emufii/wiki/Consoles). Some games offer only solo play or a separate online service. For DS, [check the selected copy](https://github.com/jojodogm-ctrl/emufii/wiki/DS#which-mode-can-i-use).

## The room will not connect

- **Coordinator unreachable** — Check the affected device’s connection. The player list can show the last successful response. If Emufii shows a maintenance notice, wait until rooms reopen.
- **The host has not finished connecting** — Keep the host’s room open. Join once setup finishes and the code appears.
- **The tunnel did not start** — Review the [session VPN request](https://github.com/jojodogm-ctrl/emufii/wiki/Privacy-and-permissions#session-vpn). If the tunnel went offline, leave and rejoin before you open the emulator.

## The match is missing inside the game

1. Compare game editions, updates and regions. For external emulators, check the emulator version too.
2. Finish the setup prompts on each device. For [GameCube or Wii](https://github.com/jojodogm-ctrl/emufii/wiki/GC-and-RVL) and [3DS or Sw](https://github.com/jojodogm-ctrl/emufii/wiki/3DS-and-NS), check that everyone also appears in the emulator lobby.
3. Have one player create a match. Everyone else should search in the same game mode, such as [local wireless on DS](https://github.com/jojodogm-ctrl/emufii/wiki/DS#start-a-wireless-match) or [Ad hoc on PSP](https://github.com/jojodogm-ctrl/emufii/wiki/PSP-and-PS2#psp).

## The screen stays black

For an emulator launch, tap **Show the emulator** if available. A permission prompt or menu may be waiting behind the black screen. Try **Launch normally** next time if offered.

For built-in DS play, choose **Stop preparation** if available and check whether someone still needs to choose a save.

## The game slows down or disconnects

Start with two players on a stable connection. Note when the problem first appears.

- **After opening another app** — [Check background access](https://github.com/jojodogm-ctrl/emufii/wiki/Privacy-and-permissions#alerts-and-background-play).
- **In a busy scene or after a few minutes** — Write down the scene and how long you played. [Standard DS wireless](https://github.com/jojodogm-ctrl/emufii/wiki/DS#standard-play-slows-down) simulates all players on each device.
- **In Dolphin NetPlay** — [Adjust the buffer](https://github.com/jojodogm-ctrl/emufii/wiki/GC-and-RVL#the-game-pauses-or-controls-feel-late). A good lobby ping alone can’t predict game speed.

## Ask for help

In [Discord](https://discord.gg/emufii), describe the last step that worked. Include device models, Android and Emufii versions, emulator versions if relevant, player count, game edition and the exact error.

> Both devices run Emufii 3.0, one on Android 15 and the other on Android 16. Two of us are playing Mario Kart DS (`AMCE`) with Leap. We see both names in the room and reach the title screen. The guest can’t find the host’s race in local wireless.

Crop codes and account details out of screenshots. Keep games, saves, keys and passwords private. Report security issues privately to the team.
