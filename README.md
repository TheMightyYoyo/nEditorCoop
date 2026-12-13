# nEditor Co-op Plugin (OMSI 2)

A real-time multiplayer co-op building plugin for **nEditor (OMSI 2)** powered by MelonLoader, allowing simultaneous multi-user map editing.

> **Disclaimer:** Unofficial community plugin (not affiliated with MB EduLab or Aerosoft). Requires a legitimate copy of **nEditor for OMSI 2**.

> **Important Note:** Always create a backup of your map folder before building in a co-op session, as unexpected sync issues or bugs may still occur.

---

## Key Features

- **Join-Code Multiplayer:** Host via `F8` Main Menu lobby to generate an `NCOOP-...` session code, featuring automatic UPnP/NAT-PMP port forwarding and Cloudflare Quick Tunnel (`trycloudflare.com`) fallback. Supports join-by-code or direct IP with duplicate-name protection (recommended 2–8 players).
- **Lobby & Asset Management:** Synchronize map saves, verify matching `nEditor` versions, check asset dependencies via `MissingAssets_<MapName>.txt` with 3D `!` warning markers, and transfer custom/freeware maps directly from host to clients (blocking paid Steam DLC).
- **Live Presence & Tools:** 3D player camera avatars with view arrows, floating name tags, live ping (`ms`), one-click camera teleport (`TP`), `F4` / `Alt + Middle Click` 3D waypoint pings, selection locking, and an interactive activity feed.
- **Real-Time Editor Synchronization:** Full live sync for objects, trees, splines (with ghost previews), real-time terrain sculpting, texture painting, whole-tile height previews, tile smoothing, water editing, custom shapes, crossing paths, traffic light timelines, and safe session sync (Undo/Redo, Save for All, Reload, and Export with active-action waiting).
- **Auto-Updater:** Background checking and downloading for new releases.

---

## Installation

1. **Prerequisites:** Install Microsoft .NET 6.0 Desktop Runtime (x64) and **[MelonLoader](https://github.com/LavaGang/MelonLoader)** nightly build `0.7.4-ci.2683` (turn on nightly builds in the installer, as the normal `0.7.3` release may not work with nEditor; if `2683` is no longer listed, pick the closest build, such as `0.7.4-ci.2684`, which is untested) onto `nEditor.exe`.
2. **Plugin Setup:** Download `Install_nEditorCoop.bat` and `nEditorCoop.dll` from **[Releases](../../releases)** and run the batch file (or place the DLL into `nEditor\Plugins\`).
3. **Windows Defender Exclusion:** Add your entire `nEditor` installation folder to Windows Security exclusions to prevent MelonLoader DLL quarantine false positives.

---

## How to Play Together

1. **Host:** Launch `nEditor.exe`, enter name, click **Create Lobby (Host)**, select map/save, copy the `NCOOP-...` code, wait for players to show `Ready`, and click **Start Session**.
2. **Clients:** Launch `nEditor.exe`, enter name, paste the join code/IP, and click **Join Lobby (Client)**.

---

## Hotkeys

| Key | Action |
| :--- | :--- |
| **`F8`** | Toggle Main Menu Co-op Lobby panel |
| **`F4`** / **`Alt + Middle Click`** | Place a 3D Waypoint Ping (`"Look here!"`) |
| **`F9`** | Quick Host (in-editor fallback) |
| **`F10`** | Quick Join (in-editor fallback) |
| **`F11`** | Disconnect |

---

## Bug Reports & Feedback

Report bugs, crashes, or sync issues on the **[Issues](../../issues)** page with your `nEditor\MelonLoader\Latest.log` file.
> **Privacy Note:** Inspect the top of `Latest.log` for personal Windows file paths before public upload, as IP addresses and join codes are automatically masked.
