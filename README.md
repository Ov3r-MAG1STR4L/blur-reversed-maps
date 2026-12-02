# Blur – Reversed Maps (LAN pack)

> **Not released yet: there is no download available for now.**

*[Version française : README.fr.md](README.fr.md)*

**23 reversed tracks** for Blur (PC), playable on LAN and in custom races, with AI that knows the new lines.

- 23 reversed tracks: name, thumbnail, minimaps, AI taking the shortcuts (except the LA River jump and the
  Russian Hill car park). They are in the custom race track list.
- A **"Reversed Maps v1"** tile in the LAN multiplayer menu: one race per reversed track, power-ups on.
- Custom races (LAN and split screen): up to **19 AI** (20 cars), difficulty one step higher
  (Normal / Hard / Hardcore), **AI with mods** when the Mods option is on.
- Career too: AI weave less, and Shannon (final boss) is tougher.

> **Online (AMAX): uninstall the pack first.** It changes files the game also uses online.

## Download

Get `Blur_Reversed_Maps_vX.Y.zip` from the **[latest release](https://github.com/Ov3r-MAG1STR4L/blur-reversed-maps/releases/latest)**.
Only download it from this page. The release notes give the zip's SHA-256.

## Requirements

- Blur for PC with [AMAX](https://amax-emu.com) installed (`amax` folder next to `Blur.exe`).
- About 150 MB of free disk space (1.5 GB the first time if your paks are not unpacked yet).
- On LAN: **every player with the same pack version** (the "v1" in the tile's name). Otherwise some players miss
  tracks: likely crash.

## Install (step by step)

1. Close Blur.
2. Right-click the downloaded zip > **Properties** > tick **Unblock** (bottom) > OK.
   Otherwise Windows shows "Windows protected your PC" when you run the pack (then: *More info* > *Run anyway*).
3. Find the Blur folder: right-click your Blur shortcut > *Open file location*.
   Usually `C:\Program Files (x86)\Activision\Blur(TM)`.
4. Unzip the `Blur_Reversed_Maps` folder **into** that folder, next to `Blur.exe`:
   `...\Blur(TM)\Blur_Reversed_Maps\Install.bat`
5. Double-click `Install.bat`. If the window says Windows does not allow writing:
   right-click `Install.bat` > **Run as administrator**.
6. Wait for the green line "Pack 1.0 installed", then press a key.
7. Start Blur as usual (with AMAX): *Multiplayer > LAN*, tile "Reversed Maps v1".

The first install unpacks `cache\gamedata.pak` and `cache\root.pak` if they are still active (a few minutes, only
once) and renames them to `.off`: the game ignores replaced files while their pak is there.

## Update

1. Double-click `Check for updates.bat`: it tells which version is installed and whether a newer one exists.
   It downloads nothing: it only offers to open this page. `Install.bat` also tells you at the end.
2. Download the new zip, close Blur.
3. Delete the old `Blur_Reversed_Maps` folder, unzip the new one in the same place.
4. Run `Install.bat`: it puts the original game back, then installs the new version, on its own.

Never delete `Blur_Reversed_Maps_backup` (next to `Blur.exe`) while the pack is installed: it holds your original
files.

## Uninstall

`Uninstall.bat` (as administrator if needed): every replaced file is put back, every added file is removed, the
game is back as it was, and the paks it set aside are renamed back (the unpacked files stay, the game ignores them).
Then the `Blur_Reversed_Maps` folder can be deleted.

## Troubleshooting

| Problem | Fix |
|---|---|
| The window closes at once | Old test version: get the one from the releases page. |
| "Blur.exe not found" | The folder is in the wrong place (step 4). |
| "AMAX is not installed" | Install [AMAX](https://amax-emu.com) first. |
| "Windows does not allow writing" | Right-click the `.bat` > *Run as administrator*. |
| Antivirus warning | A new zip holding scripts can be flagged by mistake (a `!ml` verdict is an automatic guess). The `.bat` files and `install.ps1` are plain text you can read first; `amax\dlls\aimods.dll` is the only compiled part. |
| Crash in a custom race | Set `Preset=off` in `amax\dlls\aimods.txt` (Blur folder): AI without mods. Every player the same. |

## Advanced

- **Files changed**: `gamedata\xt` (`multiplayer.bin`, `amax.bin`, `air.bin`, `finalracebook.bin`, `loc\*.loc`),
  `gamedata\events\*.csv`, `gamedata\levels\<city>\` (`actorpack.xt` and the reversed tracks' `.aid` files),
  `ui\data` (`ui_frontend.bpr`, `.ipf` minimaps), `amax\plugins\ai19`, `amax\dlls\aimods.*`. One line
  `require("ai19.ai19")` is added to `amax\plugins\plugins.lua` (your plugin list is kept).
- **Backup**: `Blur_Reversed_Maps_backup\` = the original files it replaced (same folders), `added.txt` = files it
  added, `version.txt` = installed version.
- **Other mods** (Blur Map Builder…) changing the same files: uninstall this pack *before* using them, then install
  it again. Otherwise uninstalling would put old files back over the other mod's.
- **AI mods** (`amax\dlls\aimods.txt`): `Preset=player` (default), `md` (Md's picks) or `off`. `aimods.dll` applies
  Md's "AI with mods" patch in memory: `Blur.exe` is not modified.
- **Check the zip**: `Get-FileHash .\Blur_Reversed_Maps_v1.0.zip` in PowerShell, compare with the release notes.
- **Versions**: `X.Y`, where `X` is the game-data version shown on the tile (all LAN players need the same `X`) and
  `Y` an installer-only fix.

## Credits

- "AI with mods" patch: **Md** (MDPRO, Blur Map Builder), MIT licence (`files\amax\dlls\LICENSE_aimods.txt` in the
  zip).
- Thanks to the AMAX team for keeping Blur alive online.

## Not affiliated

Fan-made, not affiliated with Activision or Bizarre Creations. Blur is a trademark of its owners.
