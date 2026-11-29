# SF2 Stormbound

An experimental Shadow Fight 2 mod for **iOS and Android ARM64**, with Hermit abilities and local multiplayer through a server running on your Mac.

This is an independent community modification, not an official Nekki release. This repository contains release downloads and instructions; it does not contain your saves, device logs, signing keys, or private project files.

## Downloads

Download the **APK**, **IPA**, and **Mac server ZIP** from [Releases](https://github.com/ANAYSSA/SF2-Stormbound/releases). Install all three from the same release. An IPA needs to be signed for your iPhone; opening it in a browser does not install it.

## Play on the same Wi-Fi

1. Connect the Mac and both phones to the same Wi-Fi network.
2. Extract the server ZIP and run `SERVER/Запустить сервер.command`, or run `python3 start_server.py --lan` from the `SERVER` directory. Python 3.10 or newer is required.
3. Allow local network access when the system asks. Keep the server running.
4. On each phone, open the **Online** act. The lobby discovers a compatible server automatically; no address, port, or room code needs to be typed.
5. Choose a player and send a challenge. The other player accepts it.

Automatic discovery uses Bonjour. If it receives no response, Android also checks a single discovery port (TCP 22223) on its current private Wi-Fi subnet, bounded to 8 seconds and at most a /24. Guest Wi-Fi with client isolation may block discovery or the connection. Manual connection remains available as a fallback. With several local servers, Android offers a choice; iPhone joins the first compatible server. Manual mode lets you choose a different room.

## Mod features

- Hermit flight and repeated lightning with **Down + Punch**.
- Directional flight controls, Punch to leave flight, Kick for an airborne explosion, and Down + Kick for the ground bomb.
- Sequential Titan assistants with three Up presses.
- The knuckle special uses two Forward taps and sends the opponent into the custom run/push-up sequence.
- Local mod menus, Act VIII encounters, a 999-second timer, and a player-usable Titan sword.
- A separate Online act, a local lobby, mirrored presentation for the second player, and three-round matches without campaign rewards.
- Player names and equipped items are exchanged before a match. LAN uses a shared WarriorPower=1000 preset and base catalog item properties; campaign upgrades and enchantments are not applied in LAN.

The included `ПРИЁМЫ.txt` documents the preserved mod controls. Features inherited from earlier builds are not a guarantee that every move and equipment combination has been tested on both platforms.

## Current status and limits

This is a **test release**. The release notes list the tests actually completed, including whether a full iPhone–Android fight has been verified.

- The server coordinates inputs; each phone runs its own game simulation. A detected mismatch stops the match. State recovery/resynchronization is not implemented.
- This is LAN play through your own server, not official raids, Game Center matchmaking, or an Internet matchmaking service.
- Android downloads target ARM64 only and use the mod's own signing certificate. They cannot update an official APK with a different signature.
- The legacy Android enchantment menu remains unsupported. Existing campaign saves are not intentionally replaced by an update.
- The server is intended for a trusted local network. It does not configure your router or expose a public Internet service.
- iPhone signing and installation are performed by the user. Keep a backup of any important save before changing installations.

## Reporting a problem

Include the release version, both device models, the exact action before the failure, and whether it happens in the lobby, loading screen, or active fight. Do not publish Apple IDs, signing certificates, full device logs containing private data, or saved profiles.
