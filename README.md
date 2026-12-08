<p align="center">
  <img src="https://s2.loli.net/2024/04/30/NJrstR1QzpoLyIT.png" alt="Timeless and Classics Guns Zero">
</p>

<h1 align="center">TaCZ-Bedrock (Android)</h1>

<p align="center">
  <a href="https://github.com/MCModderAnchor/TACZ">Timeless and Classics Guns Zero</a> for Minecraft Bedrock Edition on Android, built for <a href="https://github.com/LiteLDev/LeviLauncher-Android">LeviLauncher (LeviLaunchroid)</a>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Minecraft%20Bedrock-1.26.66.1-5B8731?logo=minecraft" alt="Minecraft Bedrock 1.26.66.1">
  <img src="https://img.shields.io/badge/LeviLauncher-1.7.2-00B4A0" alt="LeviLauncher 1.7.2">
  <img src="https://img.shields.io/badge/Platform-Android%20(arm64--v8a)-3DDC84?logo=android&logoColor=white" alt="Platform: Android arm64-v8a">
  <img src="https://img.shields.io/badge/Ported%20from-TaCZ%201.2.0%20(Java%201.20.1)-E04E14" alt="Ported from TaCZ 1.2.0">
  <img src="https://img.shields.io/badge/status-beta-0EA5E9" alt="Status: beta">
  <img src="https://img.shields.io/badge/license-GPL--3.0-blue" alt="License GPL-3.0">
</p>

---

**TaCZ-Bedrock (Android)** is a native C++ port of [Timeless and Classics Guns Zero (TaCZ)](https://github.com/MCModderAnchor/TACZ) `1.2.0` (adapted from [MRUIAW/TACZ-Bedrock](https://github.com/MRUIAW/TACZ-Bedrock)) for **Minecraft Bedrock Edition on Android** (`1.26.66.1`), running on [LeviLauncher (LeviLaunchroid)](https://github.com/LiteLDev/LeviLauncher-Android). It loads TaCZ Java gun packs **directly, without conversion**, and reproduces TaCZ's gameplay, rendering, and data formats natively on Android.

> **Status: beta.** The port is playable end to end, though minor visual, touch/UI, or device-compatibility issues may remain on certain Android devices. Please report any bugs you encounter on the [issue tracker](../../issues).

## Features

- **Java gun packs, unconverted** — drop TaCZ gun packs (folder or `.zip`) directly into the mod's `gunpacks/` directory. Guns, attachments, ammo, sounds, Lua scripts, animations, recipes, and all 20 built-in languages are read straight from the original pack files.
- **First-person and third-person rendering** — Bedrock geometry and skeletal animations, optics with lens windows, laser beams, shell ejection, muzzle flash and smoke, and PBR / Deferred rendering support on compatible Android GPUs.
- **Attachments and refit screen** — slot adapters, extended magazines, muzzle devices, optics, and lasers with live colour editing, in a Java-style refit screen with property diagrams.
- **Authentic TaCZ ballistics** — penetration, damage falloff, headshots, hitbox debugging, recoil, heat, fire modes, charged and explosive ammo, melee, and bayonets.
- **World content** — gun smith tables, ammo boxes, ammo storage, pegboards, gun display cases, targets, and target minecarts, complete with a creative-inventory catalogue.
- **In-game settings** — built-in settings screen for configuring TaCZ options directly in-game.
- **3D positional gunfire audio** and multiplayer third-person sound and state synchronisation.

## Requirements

| Component | Requirement |
| --- | --- |
| **Minecraft Bedrock (Android)** | **1.26.66.1** (Official licensed Google Play build) |
| **LeviLauncher (LeviLaunchroid)** | **1.7.2** (or compatible release) |
| **Platform & Architecture** | **Android 9.0+** (`arm64-v8a` / 64-bit ARM) |

## Installation

1. Go to the [Releases](../../releases) page and download **both** files:
   - The **`.levipack`** native mod package
   - The **`.mcaddon`** behavior & resource pack bundle
2. Open **LeviLauncher** on your Android device:
   - Import the **`.levipack`** through LeviLauncher's **Mods** manager and toggle the mod **ON**.
   - Import the **`.mcaddon`** through LeviLauncher (or open it with Minecraft) so both the TaCZ **Behavior Pack** and **Resource Pack** are installed.
3. Activate both the TaCZ **Resource Pack** and **Behavior Pack** on your world before entering, then launch Minecraft through **LeviLauncher**.

*(Note: For multiplayer, both the host/server and joining clients must run matching versions of the mod and gun packs.)*

### Adding gun packs

The default TaCZ gun pack (`tacz_default_gun`) ships bundled with the mod inside its `gunpacks/` folder. To install extra gun packs on Android:
1. Locate your LeviLauncher instance's TaCZ mod data/gunpacks directory (`.../mods/tacz/gunpacks/`).
2. Drop any TaCZ Java gun pack — as an unzipped folder or `.zip` — into `gunpacks/`.
3. Run `/tacz reload` in-game or restart Minecraft via LeviLauncher to load them.

## Versioning

Versions follow the ported TaCZ release. `1.2.0-beta.N` is the Nth test build of the TaCZ `1.2.0` port; `1.2.0` will be the stable release. Upstream TaCZ and `TACZ-Bedrock` fixes are folded into the same version line.

## Documentation

- [移植路线图 / Roadmap](docs/ROADMAP.md)
- [Changelog](CHANGELOG.md)
- [开发规范与约束 / Dev Rules](docs/HANDOFF-DEV-RULES.md)
- [交接状态与计划 / Status & Plan](docs/HANDOFF-STATUS-AND-PLAN.md)
- [实机部署与启停测试手册 / Deploy & Test](docs/HANDOFF-DEPLOY-AND-TEST.md)
- [移植适配说明 / Port 26.60](docs/PORT-26.60.md)

## Credits

- **Timeless and Classics Guns Zero** — [MCModderAnchor/TACZ](https://github.com/MCModderAnchor/TACZ). Programmers: `286799714`, `TartaricAcid`, `F1zeiL`, `xjqsh`, `ClumsyAlien`. Artists: `NekoCrane`, `Receke`, `Pos_2333`. This port would not exist without their work.
- **TaCZ-Bedrock (Upstream Bedrock Port)** — [MRUIAW/TACZ-Bedrock](https://github.com/MRUIAW/TACZ-Bedrock) by `MRUIAW`, on which this Android port is based.
- **云梦**
- **LiteLDev (`LeviLauncher-Android` & `preloader-android`)** — Android launcher, native mod preloader SDK, and technical support.

## License

- **Code:** [GNU GPL 3.0](LICENSE), the same license as TaCZ and `MRUIAW/TACZ-Bedrock`.
- **TaCZ names, gun pack designs, and assets:** © their respective authors, [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). The bundled default gun pack is redistributed unmodified under those terms; do not use it commercially.
