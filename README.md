# Extreme Sound Muffler for Horizon

Mute or lower almost any single sound, everywhere or only around a place.

This is an unofficial port of the Fabric mod **[Extreme Sound Muffler](https://modrinth.com/mod/extreme_sound_muffler)** by **LeoBeliik** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-extreme-sound-muffler/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/extreme_sound_muffler> |
| Source code | <https://github.com/LeoBeliik/ExtremeSoundMuffler> |

![Recent sounds, ready to muffle](screenshots/screen.jpg)

## What it does

- **Recent sounds** lists what you just heard, so the annoying one is easy to find.
- **Set each sound** from muted to 95%.
- **Anchors** muffle sounds only within a range of a spot, for example at your farm.
- **Search** all sounds, or list them by mod or block sounds.
- **A button in your inventory** opens it, or bind a key.

## How to use it

Open your inventory and click the small speaker button.

## Screenshots

All taken in game with this port.

| ![The button in the inventory](screenshots/inventory.jpg) |
| --- |
| The button in the inventory |

## Good to know

- A muffled sound can't get louder than its category's volume.
- The list shared between worlds is found on macOS only; per-world lists work everywhere.

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `extremesoundmuffler-4.6.0-horizon.4.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-extreme-sound-muffler/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-extreme-sound-muffler`

## Credits and licence

- **Extreme Sound Muffler** by LeoBeliik, LGPL-3.0. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **LGPL-3.0**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
