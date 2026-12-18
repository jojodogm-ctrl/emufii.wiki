**GameCube and Wii use Dolphin NetPlay.** Install [Dolphin](https://dolphin-emu.org) on each device. Use the same version and game dump. Check that everyone can open the game in Dolphin before setting up a room.

> **Back up your saves before hosting.** Depending on the host’s settings, Dolphin can send guests a GameCube memory card, game saves, the Wii Mii database or active cheat codes. Review the NetPlay synchronization settings together before joining.

## Get into the same lobby

1. [Host or join a room in Emufii](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends) and follow the setup prompt. For **Manual setup**, open NetPlay in Dolphin and use the direct connection details shown in Emufii.
2. **Host** — Open the NetPlay lobby. If Emufii asks **Is your new room ready?**, check that Dolphin shows the new lobby for this game before choosing **Room ready**.
3. **Guests** — Join that lobby and wait for the host to select the game.
4. **Host** — Check that everyone is listed and start the game **from NetPlay**. It starts for all players.

Choose the in-game mode you would use on one console, such as split-screen racing.

## Player two cannot move

For GameCube, open **Players → Mapping** in Dolphin and assign each player a different port.

With one controller per device, choose **Overlay Controls → Choose Controller → GameCube Controller 1** on every touchscreen. Even the guest assigned to port 2 uses the first controller on their own device.

## The game pauses or controls feel late

Once Emufii has measured the connection, it can suggest a **Buffer** for Dolphin’s **Fair Input Delay** mode. Start with **Balanced** and change one setting at a time.

| What you notice | What to try |
| --- | --- |
| The game keeps pausing briefly | **Fewer pauses** |
| The game runs smoothly but reacts late | **Faster controls** |

Dolphin remembers the value. Check the latest suggestion before your next session.

## The previous game opens

Save your progress, then choose **Back → Exit Emulation** in Dolphin. Return to the game list and reopen NetPlay for the new room.

If players see different results, stop the game and compare game revisions and save settings before trying again.

[GameCube games](https://github.com/jojodogm-ctrl/emufii/blob/main/COMPATIBLE-GAMES.md#gamecube) · [Wii games](https://github.com/jojodogm-ctrl/emufii/blob/main/COMPATIBLE-GAMES.md#wii) · [Connection help](https://github.com/jojodogm-ctrl/emufii/wiki/Troubleshooting#the-room-will-not-connect)
