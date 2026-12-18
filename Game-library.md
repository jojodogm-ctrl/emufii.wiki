**Tap a cover to play. Hold it to see your options.** The game card is where you choose a copy, host a room, change artwork or open a manual.

[Open the card](#open-the-game-card) · [Find missing games](#my-game-is-missing) · [Covers and manuals](#covers-and-pdf-manuals) · [Music](#game-music)

## Open the game card

- **Touchscreen** — Press and hold the game cover.
- **Handheld or controller** — Highlight the game and press <kbd>Y</kbd>.

If a tile groups several copies, choose one under **Version**. Check the filename below it, especially when comparing revisions with a friend. For DS, check for **Leap** beside **Host** after choosing the copy.

Choose **Play** for solo play or [Host](https://github.com/jojodogm-ctrl/emufii/wiki/Play-with-friends#host-a-room) to start a room. [If Host is missing](https://github.com/jojodogm-ctrl/emufii/wiki/Troubleshooting#there-is-no-host-button), check the game’s multiplayer mode.

## My game is missing

**The library is empty**

1. Open **Settings → Library → ROM folder**. Select a folder containing your games. If Android blocks the storage root or the main Download folder, use a subfolder such as `Games`. Emufii scans folders inside it too.
2. Select **Rescan now** and wait for **Library scanned**. Return to **All games** and clear the search.
3. If you changed SD cards, grant access to the folder again. Use **Second folder** to keep both locations in the library.

**Only some games are missing**

| Missing games | Where to look |
| --- | --- |
| Every game for one system | Enable that system under **Settings → Consoles**. |
| Games you play solo | Turn off the **Games without Emufii Online** filter under **Settings → Emufii Online**. |
| A tile you removed | **Settings → Library → Games removed from the menu → Restore all** brings back every hidden tile. Removing a tile leaves the file on your device. |

## Covers and PDF manuals

Emufii checks for missing covers automatically and keeps your custom images. During setup, you can download the optional LaunchBox database or choose **Open SteamGridDB** to sign in and copy your API key.

A tile with initials can still launch a game. Choose **Images** on the game card to pick your own cover. See **Settings → Artwork** for additional sources.

To read a manual, choose **Box** and import your PDF in the case viewer. The limit is **64 MB**. Keep the original file available in case you need to open it again.

**Box is missing.** On systems with [3D cases](https://github.com/jojodogm-ctrl/emufii#3d-boxes), Emufii hides **Box** and **Box opening animation** if WebView is unavailable. It also hides them on devices with 16 KiB memory pages running Android System WebView `124.0.6367.219`. Check for a WebView update and reopen Emufii. **Play** still opens the game directly.

## Game music

Open **Music** to browse albums from supported games. Tap a track’s star or highlight it and press <kbd>Y</kbd> to save it. Choose **Shuffle favourites** to play your selection.

- For the clip you hear while browsing covers, check **Settings → Appearance → Game music**.
- For compatible Wii games, select **Wii music** and choose the Dolphin folder containing `Wii/keys.bin`, or select your own `keys.bin` or `otp.bin`. Keep these files private.
