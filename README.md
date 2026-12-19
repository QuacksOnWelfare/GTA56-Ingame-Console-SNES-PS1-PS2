# GTA 6 In-Game Console Mod (PS5 13.60)

Play **SNES**, **PlayStation 1**, and **PlayStation 2 (Beta)** games directly inside **GTA 6** on a jailbroken PS5—either on the in-game TV or in full screen with 60 Hz VSync.

Built as a single all-in-one PS5 payload (`mvfg120-console5e.elf`) that bundles the in-game console, the Hardware Vulkan PS2 GS plugin, and the `ps6core` PS2 sidecar.

---

## Current Status

- **SNES:** Stable — full speed, 60 Hz VSync full screen, audio working.
- **PS1:** Stable — full speed, 60 Hz VSync full screen, audio working.
- **PS2 (Beta / Experimental):** Games boot and play inside GTA 6 using Hardware Vulkan GS, **but FPS is still very low and it needs a lot more work.**
  - Tested titles including *Need for Speed: Most Wanted*, *Scarface*, and *GTA: Liberty City Stories* launch and play without crashing GTA 6, but 3D gameplay drops to low FPS because the PS2 Vulkan renderer shares the PS5 GPU with GTA 6 running in the background.
  - Contributors and pull requests focused on PS2 performance and Vulkan pipelining are very welcome!
- **Stable SNES + PS1 Backup:** If you only want rock-solid SNES and PS1 without PS2, use `mvfg120-console4k.elf` from the Releases page.

---

## Requirements

- Jailbroken PS5 on **Firmware 13.60**
- **Payload Manager** (v0.6.6+)
- **GTA 6** (`PPSA38500`)
- Your own legally dumped ROMs / ISOs / CHDs and BIOS files (**not included**)

---

## PS5 Folder Paths

Place your games and BIOS files in these folders on the PS5 before launching:

- **SNES games (`.sfc` / `.smc`):** `/data/snes9x/roms/`
- **PS1 games (`.cue` + `.bin`):** `/data/homebrew/PPSA99169/content/psx/`
- **PS1 BIOS:** RetroArch system/BIOS folder on PS5
- **PS2 games (`.iso` / `.chd`):** `/data/PCSX2/games/`
- **PS2 BIOS:** `/data/PCSX2/bios/`
- **PS2 config & memory cards (auto-created):** `/data/ps6core/opts.txt` and `/data/ps6core/memcards/`
- **Logs (for bug reports):** `/data/ps5-fg/logs/ps5-worker.txt`, `/data/ps5-fg/logs/ps5-fg-loader.txt`, and `/data/ps6core/core.log`

---

## Installation & Usage

1. Copy `mvfg120-console5e.elf` (with its `meta.json`) into `/data/pldmgr/payloads/local/mvfg120-console5e/` on your PS5.
2. Start **mvfg120-console5e** in Payload Manager. (It automatically extracts `/data/ps5-fg/tvgs-plugin.bin`, stops any old `ps6core`, and starts `ps6core` in the background.)
3. Launch **GTA 6**.
4. **Controls:**
   - **Touchpad:** Open / close the in-game console menu
   - **Circle:** Go back a menu
   - **Full-screen toggle:** Available inside the console menu (uses 60 Hz VSync)

---

## Known Issues

- **PS2 is still Beta:** Heavy 3D games (*Need for Speed: Most Wanted*, *Scarface*, etc.) run at very low FPS in gameplay and need significant GPU/EE optimization.
- **Missing cover art:** Games without a matching cover image filename on disk show a placeholder case on the shelf.

---

## Building from Source

See the build scripts and notes inside:
- `mvfg-tv/` — Main GTA 6 in-game TV/console module, 60 Hz VSync full-screen hook (`tvfs.inc`), menu/host (`lrhost.inc`, `tvcard.inc`), and all-in-one loader (`ps6core_bundle.inc`)
- `emu/` — SNES and PS1 core sources and build scripts
- `PS6SX2/` — PS2 sidecar core (`ps6core`) and GS streaming bridge
- `ps5sx2-ps6-changes/` — Patch (`ps5sx2-6ca7271-console-changes.patch`) plus modified/added PS5SX2 files (AA1 Null renderer fix, `ps2gs` Vulkan plugin, EE speedhacks)

---

## Credits & Disclaimer

Built on top of open-source work from the PS5 homebrew community, PS5 Payload SDK, libretro, PCSX2, PS5SX2, and PS6SX2.  
**No ROMs, ISOs, BIOS files, or copyrighted game assets are included in this repository.**

https://www.youtube.com/watch?v=jvLUnqbhpHQ

https://discord.com/invite/4gRcYtTQ5c
