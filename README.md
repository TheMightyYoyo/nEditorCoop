# nEditor Co-op Plugin (OMSI 2)

**Build OMSI 2 maps together in real time.** A co-op plugin for **nEditor**, powered by MelonLoader.

**[⬇ Download](https://github.com/TheMightyYoyo/nEditorCoop/releases/latest)** · **[Install](#install)** · **[Play together](#play-together)** · **[Help](#something-not-working)**

> ⚠️ **Back up your map folder before a co-op session.** Sync issues or bugs can still happen.

---

## Install

Your **nEditor folder** is the one that contains `nEditor.exe`.

1. **Install .NET:** get the [.NET 6.0 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/6.0).
2. **Add MelonLoader:** download [MelonLoader-0.7.4-ci.2683-nEditor.zip](https://github.com/TheMightyYoyo/nEditorCoop/releases/download/v0.33.2/MelonLoader-0.7.4-ci.2683-nEditor.zip). Right-click it → **Properties** → tick **Unblock** (if shown), then extract it into your nEditor folder. `winhttp.dll` should end up next to `nEditor.exe`.
3. **Add the mod:** download [nEditorCoop.dll](https://github.com/TheMightyYoyo/nEditorCoop/releases/latest/download/nEditorCoop.dll) and put it in the `Plugins` folder inside your nEditor folder (create the folder if it isn't there).
4. **Start nEditor.** The first start takes longer while MelonLoader prepares the game files. Then press `F8`.

That's it. The mod updates itself; restart nEditor when it asks.

> ✅ **Tested with:** nEditor `1.3.0` with MelonLoader `0.7.4-ci.2683` (the zip above) or `0.7.5`. If you already use one of these two, keep it. We recommend the zip for new installs. nEditor beta versions and other MelonLoader versions are untested.

> 🔄 **Coming from v0.33.5 with nEditor 1.3.0?** The old version does not start there, so it cannot update itself. Close nEditor and replace `nEditorCoop.dll` in the `Plugins` folder by hand once (step 3).

<details>
<summary>Other ways to install</summary>

- **Installer script:** after step 2, download `Install_nEditorCoop.bat` and `nEditorCoop.dll` from [Releases](https://github.com/TheMightyYoyo/nEditorCoop/releases/latest) into the same folder and run the `.bat`.
- **Official MelonLoader installer:** instead of the zip, use [MelonLoader](https://github.com/LavaGang/MelonLoader), pick `0.7.5`. Its first start needs an internet connection. `0.7.3` may not work with nEditor. If anything goes wrong, use the zip.

</details>

---

## Play together

| Host | Join |
| :--- | :--- |
| 1. Start nEditor and enter your name. | 1. Start nEditor and enter your name. |
| 2. Click **Create Lobby (Host)** and pick the map and save. | 2. Paste the host's code (or IP). |
| 3. Send your `NCOOP-...` code to your friends. | 3. Click **Join Lobby (Client)**. |
| 4. When everyone shows `Ready`, click **Start Session**. | |

Everyone in a session needs the same version. Older versions cannot join. Recommended for 2–8 players.

---

## What you can do

- **Build together:** objects, trees, splines (with ghost previews), terrain sculpting and whole-tile height previews, tile smoothing, texture painting, water, custom shapes, crossings with their paths, traffic light timelines, repeated objects along roads, map settings, entry points and aerial images.
- **Stay in sync:** Undo/Redo, Save for All, Reload and Export. Saving and exporting wait for unfinished moves, and while one player exports, the others wait.
- **Save protection:** automatic backups in `OMSI 2\nEditorCoop_Backups` and a check after every export. It also works when you build alone and can be switched off there.
- **See each other:** 3D camera avatars with name tags, live ping, teleport to a player (`TP`), waypoint pings, selection locking and an activity feed.
- **Connect easily:** join by code or IP, with automatic port forwarding (UPnP/NAT-PMP) and a Cloudflare tunnel as fallback.
- **Share maps:** the host can send custom or freeware maps to the others (paid Steam DLC is blocked). Files made with nEditor (custom shapes, crossings) are sent, and only if they are missing or different. Missing assets are listed in `MissingAssets_<MapName>.txt` and marked with a 3D `!`.

---

## Hotkeys

| Key | Action |
| :--- | :--- |
| **`F8`** | Open or close the co-op lobby |
| **`F4`** / **`Alt + Middle Click`** | Place a 3D waypoint ping ("Look here!") |
| **`F9`** | Quick Host (in the editor) |
| **`F10`** | Quick Join (in the editor) |
| **`F11`** | Disconnect |

---

## Something not working?

| What you see | What to do |
| :--- | :--- |
| `Waiting for MelonLoader to create the game files` | Normal on the first start. Give it a few minutes. |
| `UnityEngine.CoreModule` errors, or files still missing after 5 minutes | Delete the `MelonLoader` folder, `winhttp.dll` and `version.dll` from your nEditor folder, then do step 2 again. |
| MelonLoader installer says `rate limit exceeded` | Skip the installer and use the zip from step 2. |
| The mod does not start after updating nEditor to 1.3.0 | Close nEditor and put the latest `nEditorCoop.dll` into the `Plugins` folder by hand. |
| You can't join, or it says everybody needs the same `nEditorCoop.dll` | Everyone needs the same version. Get the latest one from [Releases](https://github.com/TheMightyYoyo/nEditorCoop/releases/latest). |
| Files disappear, or MelonLoader doesn't start | Your antivirus may be blocking it. Add your nEditor folder to Windows Security exclusions. |
| `OMSI folder not found` | Choose your OMSI 2 folder in the co-op menu (`F8`). If that does not work, close nEditor, open `nEditor\UserData\MelonPreferences.cfg` in Notepad and set `OmsiPathOverride` to your OMSI 2 folder (the one with `Maps` inside). Keep the single quotes. Your path may be different, this is only an **example**: `OmsiPathOverride = 'C:\Program Files (x86)\Steam\steamapps\common\OMSI 2'` |

**Still stuck?** Open an [Issue](https://github.com/TheMightyYoyo/nEditorCoop/issues) and attach `nEditor\MelonLoader\Latest.log`. IP addresses and join codes are hidden in it automatically, but check the top of the file for personal Windows folder names first.

---

<sub>Unofficial community plugin, not affiliated with MB EduLab or Aerosoft. Requires a legitimate copy of nEditor for OMSI 2.</sub>
