# SF2 Stormbound

An experimental Shadow Fight 2 mod for **iOS and Android ARM64**, with Hermit abilities and a built-in local multiplayer host. One phone hosts the room; the other joins over the same Wi-Fi. A computer is not required for hosting.

This is an independent community modification, not an official Nekki release. This repository contains release downloads and instructions; it does not contain your saves, device logs, signing keys, or private project files.

## Downloads

Download the **Android APK ZIP** and **IPA** from [Releases](https://github.com/ANAYSSA/SF2-Stormbound/releases). Use both **test6** downloads together. Extract the APK from its ZIP before installing. Older test5/test5.1 clients do not support the new selection contract. The desktop server is optional. An IPA needs to be signed for your iPhone; opening it in a browser does not install it.

## Play on the same Wi-Fi

1. Connect both phones to the same Wi-Fi network and allow local network access when asked.
2. On each phone, open the **Online** act.
3. One player chooses **Create room**; the other chooses **Find players**. No address, port, or code needs to be typed.
4. Choose your fighter and arena before sending a challenge. Shadow uses your equipped items; other fighters use their own mobile presets. The inviter chooses the arena. The other player accepts the challenge.
5. Keep the hosting phone in the game. Closing the lobby keeps the room open; disconnecting the host closes it. On iOS, backgrounding the game also stops hosting.

Automatic discovery uses Bonjour. If it receives no response, both platforms also check a single discovery port (TCP 22223) on its current private Wi-Fi subnet, bounded to 8 seconds and at most a /24. Guest Wi-Fi with client isolation may block discovery or the connection. Manual connection remains available as a fallback. With several local servers, Android offers a choice; iPhone joins the first compatible server. Manual mode lets you choose a different room.

## Fighters and arenas

The current LAN menu offers Shadow, Lynx, Hermit, Butcher, Wasp, Widow and Shogun, plus six arenas. This is a finite roster using existing mobile resources, not the complete Switch roster. Android Unity resources are stored uncompressed inside the APK for direct reads, so the APK is approximately 1.9 GB; its ZIP download is smaller.

## Mod features

- Hermit flight and repeated lightning with **Down + Punch**.
- Directional flight controls, Punch to leave flight, Kick for an airborne explosion, and Down + Kick for the ground bomb.
- Sequential Titan assistants with three Up presses.
- The knuckle special uses two Forward taps and sends the opponent into the custom run/push-up sequence.
- Local mod menus, Act VIII encounters, a 999-second timer, and a player-usable Titan sword.
- A separate Online act, a local lobby, mirrored presentation for the second player, and three-round matches without campaign rewards.
- Player names and equipped items are exchanged before a match. LAN uses a shared WarriorPower=1000 preset and base catalog item properties; campaign upgrades and enchantments are not applied in LAN.

The release's `MOVES-RU.txt` documents the preserved mod controls. Features inherited from earlier builds are not a guarantee that every move and equipment combination has been tested on both platforms.

## Current status and limits

This is a **test release**. The release notes list the tests actually completed, including whether a full iPhone–Android fight has been verified.

- Built-in rooms allow two players, including the hosting phone.
- The server coordinates inputs; each phone runs its own game simulation. A detected mismatch stops the match. State recovery/resynchronization is not implemented.
- This is LAN play through your own server, not official raids, Game Center matchmaking, or an Internet matchmaking service.
- Android downloads target ARM64 only and use the mod's own signing certificate. They cannot update an official APK with a different signature.
- The legacy Android enchantment menu remains unsupported. Existing campaign saves are not intentionally replaced by an update.
- The server is intended for a trusted local network. It does not configure your router or expose a public Internet service.
- iPhone signing and installation are performed by the user. Keep a backup of any important save before changing installations.

## Reporting a problem

Include the release version, both device models, the exact action before the failure, and whether it happens in the lobby, loading screen, or active fight. Do not publish Apple IDs, signing certificates, full device logs containing private data, or saved profiles.
