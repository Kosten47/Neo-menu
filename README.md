<img width="300" height="169" alt="skylanders (1)" src="https://github.com/user-attachments/assets/351a4fa1-e345-4f0a-9b88-4a89b00716d6" />

# Neo-menu
A mod menu for Skylanders Giants on PS3.

## Features

**CHEATS**
- Infinite Money
- One-Hit Kill
- Infinite Health - placeholder only, it may come in a later version

**PLAYER**
- No Figures (Portal) - play without figures on the portal
- Load Skylander
- Unload Player 1
- Unload Player 2
- Unload All Skylanders

## Controls
- L1 / R1 - switch tab
- D-Pad Up / Down - select
- X - toggle / open
- Circle - close menu
- R3 + D-Pad Right (or L1 + D-Pad Right) - open menu

## Requirements
- Skylanders Giants, **BLES01689** only - any other version is untested
- CFW (CEX) - **HEN is not tested**
- Your own original `EBOOT.BIN` from your copy of the game

## Installation
1. Start `SkyGiantsEbootTool.exe` and select your original `EBOOT.BIN`.
2. It creates `EBOOT_patched.BIN` next to it. Rename it to `EBOOT.BIN` and copy it into your game folder (`PS3_GAME/USRDIR/`).
3. Copy both SPRX files to `/dev_hdd0/tmp/`:
   - `skygiants_mod.sprx`
   - `skygiants_menu.sprx`
4. Start the game. The menu is open. Circle closes it, R3 + Right and L1 + Right can be used to open it again.

## Notes
- **Untested:** using a real portal, or a real portal with your own real Skylander - this may cause problems.
- **Untested:** HEN. Only CFW on CEX has been tested.
- Only **BLES01689** is supported. Everything else is untested.
- Infinite Health is a placeholder and does nothing yet.
