You can try a room as a guest. Before accepting a permission, check which feature needs it.

[Rooms and friends](#rooms-and-friends) · [VPN](#session-vpn) · [Accessibility](#seamless-launch-and-automatic-filling) · [Notifications and battery](#alerts-and-background-play)

## Rooms and friends

| When you… | What happens |
| --- | --- |
| Choose **Continue as a guest** | Your friend code stays on this device. When you join a room, Emufii sends the identifier behind that code and your nickname to the coordinator. |
| Sign in with Discord | Your friend code and friends follow you across devices. Emufii reads your Discord ID, name, avatar and any roles on the Emufii Discord server. |
| Host or join a room | The coordinator manages membership, presence and invitations. Other players can see your nickname and game. |
| Choose **Private** before hosting | The room stays off the public list. Anyone with the code can join, so share it privately. |

Each player supplies their own game. Standard DS wireless and built-in NES, SNES and N64 rooms exchange inputs and synchronization data. Separate emulators control their own sharing. Check [Dolphin’s save and memory card settings](https://github.com/jojodogm-ctrl/emufii/wiki/GC-and-RVL) before hosting.

For solo play, leave the session and turn off **Settings → Emufii Online**. This stops sessions, presence and invitations. Artwork, game details and optional music sources can still use the network. A provider you configure can receive searches or track requests.

## Session VPN

Some rooms ask Android to open a VPN so that emulators can reach each other. In PS2 sessions, the relay may also handle DNS lookups from your device.

[Android allows one active VPN per user or profile](https://developer.android.com/develop/connectivity/vpn). Starting the session VPN can interrupt your existing VPN. If you rely on that connection for work or privacy, keep it active and choose a mode that doesn’t need the Emufii VPN. Check your usual VPN again after playing.

## Seamless launch and automatic filling

**Settings → Consoles → Seamless launch** opens Android’s accessibility settings. The helper can hide an emulator’s startup screen and fill in supported multiplayer menus. Use **Manual setup** where offered if you prefer to enter the details yourself. Built-in NES, SNES and N64 play works without this permission.

### The option is greyed out

Accessibility access can read your screen and interact with apps on your behalf. Enable it only if you trust the installed app and want the helper. [Verify the APK](https://github.com/jojodogm-ctrl/emufii/wiki/Install-and-update#check-the-apk-signature) and review [Android’s guidance on restricted settings](https://support.google.com/android/answer/12623953?hl=en).

1. Tap the disabled Emufii entry in Android’s accessibility list once.
2. Open Emufii’s **App info → ⋮ → Allow restricted settings**, if available.
3. Return to **Accessibility → Emufii** and enable the helper. If it stops responding after an update, turn it off and back on there.

## Alerts and background play

- **Invitations** — Check **Settings → System → Notifications** for alerts.
- **Disconnects when you open another app** — Check **Settings → System → Battery optimisation**. Excluding Emufii can keep a session running in the background and may use more battery.
- **Party panel** — The separate overlay permission lets the panel appear over a game.

## Crash reports and feedback

When Emufii offers to send a crash report, you can decline, send it once or enable automatic reports. Change your choice under **Settings → System → Crash logs**. Reports go to the Emufii GlitchTip server, which sees your connection IP address.

To send a description and an optional screenshot, use **Settings → System → Help → Report a problem**. Review the image for personal details before sending it.
