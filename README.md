# nEditor Co-op Mod (OMSI 2)

A real-time multiplayer co-op building mod for **nEditor (OMSI 2)** powered by MelonLoader, allowing multiple map builders to create and edit the same map together simultaneously.

> **Disclaimer:** This is an unofficial community mod and is not affiliated with MB EduLab or Aerosoft. Requires a legitimate copy of **nEditor for OMSI 2**.
>
> **Important Note:** Always create a backup of your map folder before building in a co-op session, as unexpected sync issues or bugs may still occur.

---

## Key Features

- **Join-Code Multiplayer (No VPN or Port Forwarding Needed):**
  - Host a lobby in the Main Menu and share a single **`NCOOP-...` Session Code** (`Copy Code`).
  - Automatically handles router port forwarding (**UPnP / NAT-PMP**) with a built-in **Cloudflare Quick Tunnel** fallback (`trycloudflare.com`) for CGNAT / DS-Lite connections.
  - Join via Session Code or direct IP, with automatic duplicate-name protection.
  - **Player Limit:** No hard player cap (recommended **2–8 players** for optimal performance, depending on the host's PC and upload speed).
- **Main Menu Lobby (`F8` to toggle):**
  - Choose Map & Save together, verify matching `nEditor` versions across players, check required `.sco`, `.sli`, and tree assets (`MissingAssets_<MapName>.txt`), and display floating **3D `!` warning markers** in the editor where assets are missing locally.
  - **Host-Controlled Map Transfer (with Anti-Piracy Protection):** The host can send custom/freeware map folders directly to clients in the lobby, while paid Steam DLC maps are automatically blocked from being shared.
- **Live Co-op Presence & Team Tools:**
  - 3D player camera avatars with directional view arrows, floating name tags, live ping (`ms`), and one-click camera teleport (`TP`).
  - **3D Waypoint Pings (`F4` or `Alt + Middle Click`)**, **Selection Locking**, and an **Activity Feed** with click-to-teleport.
- **Full Real-Time Editor Sync:**
  - **Objects, Trees & Splines:** Place, move, rotate, scale, replace, delete, split, cut, snap, and attach objects and splines with live 3D ghost previews.
  - **Terrain & Water:** Real-time terrain sculpting, live texture painting with automatic layer sync, live whole-tile height previews, tile smoothing, water editing, and tile creation/deletion.
  - **Custom Shapes, Crossings & Traffic Rules:** Full custom shape editing and texture palette sync, crossing paths, traffic light timelines, speed limits, priorities, traffic densities, and `"SAVE CROSSING TO OMSI"`.
  - **Safe Session Sync:** Synchronized **Undo / Redo**, **Save for All**, **Reload Map from OMSI**, and **Export to OMSI 2** (automatically waiting briefly if another player is actively dragging, sculpting, or painting).
- **Built-in Auto-Updater:** Automatically checks for and downloads new releases in the background.

---

## Installation

1. **Prerequisites:**
   - Install the **Microsoft .NET 6.0 Desktop Runtime (x64)** if not already installed.
   - Install **[MelonLoader](https://github.com)** (`v0.7.4` or newer) onto your `nEditor.exe`.
2. **Install nEditor Co-op Mod:**
   - Download **`Install_nEditorCoop.bat`** and **`nEditorCoop.dll`** from **[Releases](../../releases)** into the same folder and run **`Install_nEditorCoop.bat`** (or drop `nEditorCoop.dll` directly into `nEditor\Plugins\`).
3. **Add Windows Defender Exclusion (Recommended):**
   - Because MelonLoader injects DLLs (`winhttp.dll` and `nEditorCoop.dll`) into `nEditor.exe`, Windows Defender may falsely flag or quarantine them.
   - Open **Windows Security** -> **Virus & threat protection** -> **Manage settings** -> **Exclusions** -> **Add an exclusion** -> **Folder**, and select your entire `nEditor` installation folder.

---

## How to Play Together

1. **Host:** Launch `nEditor.exe`, enter your Player Name, click **Create Lobby (Host)**, select your Map & Save, click **Copy Code**, and send the `NCOOP-...` code to your friends. Once everyone shows `Ready`, click **Start Session**.
2. **Clients:** Launch `nEditor.exe`, enter your Player Name, paste the Host's `NCOOP-...` Join Code (or IP), and click **Join Lobby (Client)**.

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

If you run into any bugs, crashes, or sync issues, please open a ticket on the **[Issues](../../issues)** page and attach your `nEditor\MelonLoader\Latest.log` file so we can reproduce and fix the problem.
> **Privacy Note:** While the mod automatically masks IP addresses and join codes in its own log entries, please check the top of `Latest.log` for personal Windows paths before uploading it publicly.
