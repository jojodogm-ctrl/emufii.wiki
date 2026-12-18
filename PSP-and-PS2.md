Set up [PPSSPP for PSP](#psp) or [ARMSX2 for PS2](#ps2) on every device before hosting. Turn on **Settings → Emufii Online** and enable the console in **Settings → Consoles** if a setup option is missing.

## PSP

1. Open [PPSSPP](https://www.ppsspp.org), choose the memory-stick folder and return to the emulator menu. Exit any running game.
2. In Emufii, open **Settings → Emufii Online → PPSSPP automatic setup**.
3. Choose the **folder containing** `PSP/SYSTEM/ppsspp.ini`. For example, if the full path is `Games/Portable/PSP/SYSTEM/ppsspp.ini`, select **Portable**.
4. Once the setting shows **Ready**, [host or join a room](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends). Follow the launch prompt and select **Ad hoc** inside the game. One player creates the match and the others join.

If you move the memory-stick folder, grant Emufii access to the new location. Exit to PPSSPP’s menu before switching between private and public play.

## PS2

First, check the game’s manual for **LAN** or **System Link**. A game with only split-screen multiplayer can’t use a PS2 network room.

1. Complete [ARMSX2](https://github.com/ARMSX2/ARMSX2) setup and close any running game. **Back up your memory cards.**
2. In Emufii, choose **Settings → Emufii Online → PS2 network profile**. Choose the custom ARMSX2 folder containing `memcards`. If your card is in `Games/ARMSX2/memcards`, select **ARMSX2**.
3. Let Emufii prepare the network profile. It uses a copy of the memory card where possible. If some saves didn’t fit, keep the original and inspect the copy before playing.
4. [Meet in an Emufii room](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends). The host creates a **LAN** or **System Link** match inside the game. Guests open the same mode and join.

**Can’t find the profile?** A prompt may shorten the path to **Settings → PS2 network profile**. Look under **Emufii Online**. If several BIOS files appear, select the one ARMSX2 uses and retry setup.

## Public servers

Some PSP and PS2 games offer **Play on a revival server** on the game card. To meet there, select the same community server and follow its prompts. For a private Emufii room, choose **Private** before selecting **Host**.

[PSP games](https://github.com/jojodogm-ctrl/emufii/blob/main/COMPATIBLE-GAMES.md#psp) · [PS2 games](https://github.com/jojodogm-ctrl/emufii/blob/main/COMPATIBLE-GAMES.md#playstation-2) · [Connection help](https://github.com/jojodogm-ctrl/emufii/wiki/Troubleshooting#the-room-will-not-connect)
