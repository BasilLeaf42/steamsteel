# Steam & Steel: Total War
 A modification for Medieval II: Total War, set in the late Victorian era.

## Requirements

- **The Steam version of Medieval II: Total War, with Kingdoms.** Steam & Steel runs on the M2EX engine, which only supports the Steam executable. GOG, CD and other copies are not supported.
- Windows 10 or 11, 64-bit.
- About 30 GB of free space for the installed mod, and about 65 GB while installing. The archive, the extracted files and the installed mod are all on disk until Setup's cleanup option removes the first two.
- [7-Zip](https://www.7-zip.org/) to extract the download.

## Install (recommended)

1. **Extract the whole archive first.** Right-click `Steam_and_Steel_<version>.7z` and choose *7-Zip > Extract to "Steam_and_Steel_<version>\"*. Don't run Setup from inside the archive window: it needs the `payload` folder next to it.
2. In the extracted folder, run `Steam_and_Steel_Setup.exe`. Keep `payload` in the same folder as Setup.
3. When Setup asks for the game folder, pick the folder that contains `medieval2.exe`. Usually that is `C:\Program Files (x86)\Steam\steamapps\common\Medieval II Total War`, or the same path inside another Steam library.
4. If you already have a `mods\steamsteel` folder, Setup warns you that it will be replaced. Back up your saves (`mods\steamsteel\saves`) first.
5. Start the game with the **Steam & Steel** shortcut in the Start menu, or on the desktop if you ticked that box. Steam must be installed and logged in; the shortcut starts it if it isn't running.

Don't start the mod from Steam's normal *Play* button or from `medieval2.exe`. Those launch the base game.

## If Setup or the game fails

| Problem | Fix |
| --- | --- |
| Setup says files are missing, or fails right away | You ran it from inside the archive, or moved it away from `payload`. Extract everything and run it from the extracted folder. |
| Setup won't accept the folder | Pick the folder that contains `medieval2.exe` and a `data` folder. |
| "Could not find its branded game executable" | `SteamAndSteel.exe` is missing from the game folder. Reinstall, or follow the manual install below. |
| Missing `msvcp140.dll`, `vcruntime140.dll` or similar | Run `payload\prerequisites\vc_redist.x64.exe`, then start the game again. |
| Antivirus deletes or blocks `SteamAndSteel.exe` or `M2EX.exe` | Allow them. They are the patched M2EX engine. |
| The game starts as plain Medieval II | Use the Steam & Steel shortcut, or the manual launch command below. |
| Crash after updating from an older version | Delete the old `mods\steamsteel` folder completely, then reinstall. Old files left behind break new versions. |

When you report a crash, attach `system.log.txt` from the Medieval II folder.

## Manual install (if Setup doesn't work for you)

1. Extract the archive as in step 1 above.
2. Copy `payload\steamsteel` into `<Medieval II folder>\mods\`, so you get `mods\steamsteel\data`.
3. Copy everything inside `payload\m2ex_root` into `<Medieval II folder>`, next to `medieval2.exe`. Let it add files, and say no if it asks to overwrite an existing `steam_api64.dll`.
4. Copy `mods\steamsteel\SteamAndSteel.exe` into `<Medieval II folder>`.
5. If you get runtime DLL errors, run `payload\prerequisites\vc_redist.x64.exe`.
6. Start the game by double-clicking `mods\steamsteel\Launch Steam & Steel.vbs`. Or open a command prompt in the Medieval II folder and run:

   ```
   SteamAndSteel.exe "@mods\steamsteel\steamsteel.cfg" --features.mod=mods/steamsteel
   ```

   You can make a desktop shortcut to that command.
