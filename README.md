# nEditor Co-op Mod (OMSI 2)

A real-time multiplayer co-op building mod for **nEditor (OMSI 2)** powered by MelonLoader, allowing multiple map builders to create and edit the same map together simultaneously.

> **Disclaimer:** This is an unofficial community mod and is not affiliated with MB EduLab or Aerosoft. Requires a legitimate copy of **nEditor for OMSI 2**.

---

## Key Features

- **OpenOMSI-Style Join-Code System (No VPN or Manual Port Forwarding Needed):**
  - Host a lobby in the Main Menu and share a single **`NCOOP-...` Session Code** with a one-click **`Copy Code`** button.
  - Automatically configures router port forwarding via **UPnP / NAT-PMP** and includes a built-in **Cloudflare Quick Tunnel** fallback (`trycloudflare.com`) for CGNAT / DS-Lite connections.
  - Clients can join via Join Code or direct IP (starts with a clean empty input field and automatic duplicate-name protection).
- **Main Menu Lobby (`F8` to toggle):**
  - Select Map & Save together, verify required `.sco`, `.sli`, and tree assets across all players, and generate a categorized **`MissingAssets_<MapName>.txt`** report.
  - **Direct Map Transfer from Host:** Clients who don't have the selected map yet (or have an outdated version) can download the entire map folder directly from the host inside the lobby.
- **Multi-Client Presence & Team Tools:**
  - Custom 3D editor camera avatars with color-coded lenses, viewfinders, thick 7.5 m directional view arrows, floating 3D name tags, live ping (`ms`), and one-click camera teleport (`TP`).
  - **3D Waypoint Pings (`F4` or `Alt + Middle Click`)**, **Selection Locking**, and **Activity Feed** click-to-teleport.
- **Full Real-Time Editor Sync:**
  - **Objects, Trees & Splines:** Place, move, rotate, scale, replace, delete, split, cut, snap, and parent/attach objects and spline attachments with live 3D ghost previews.
  - **Terrain & Water:** Live terrain height sculpting, live texture painting & layer sync (`AddTerrainLayer` / `DeleteTerrainLayer`), live whole-tile height preview, tile connection smoothing, water editing, and tile creation/deletion.
  - **Custom Shapes, Crossings & Traffic Rules:** Full custom shape sync, crossing paths, traffic light timelines, speed limits, priorities, traffic densities, and `"SAVE CROSSING TO OMSI"`.
  - **Session Sync:** Synchronized **Undo / Redo**, **Save for All**, **Reload Map from OMSI**, and **Export to OMSI 2**.
- **Built-in Auto-Updater:** Automatically checks GitHub Releases on startup and downloads updates in the background.

---

## Installation

1. **Prerequisites:**
   - Install the **Microsoft .NET 6.0 Desktop Runtime (x64)** if not already installed.
   - Install **[MelonLoader](https://github.com)** (`v0.7.4` or newer) onto your `nEditor.exe`.
2. **Install nEditor Co-op Mod:**
   - Download **`nEditorCoop_v0.32.0.zip`** from **[Releases](../../releases)**, extract it, and run **`Install_nEditorCoop.bat`** (or place `nEditorCoop.dll` manually into `nEditor\Plugins\`).
3. **Add Windows Defender Exclusion (Recommended):**
   - Because MelonLoader injects DLLs (`winhttp.dll` and `nEditorCoop.dll`) into `nEditor.exe`, Windows Defender may falsely flag or quarantine them.
   - Open **Windows Security** -> **Virus & threat protection** -> **Manage settings** -> **Exclusions** -> **Add an exclusion** -> **Folder**, and select your entire `nEditor` installation folder.

---

## How to Play Together

1. **Host:** Launch `nEditor.exe`, enter your Player Name, click **Create Lobby (Host)**, choose your Map & Save, click **Copy Code**, and send the `NCOOP-...` code to your friends. Once everyone shows `Ready`, click **Start Session**.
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

If you run into any bugs, crashes, or sync issues, please open a ticket on the **[Issues](../../issues)** page and attach your `nEditor\MelonLoader\Latest.log` file so we can reproduce and fix the problem quickly.
