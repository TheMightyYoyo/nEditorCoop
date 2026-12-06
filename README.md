# nEditor Co-op Mod (OMSI 2)

A real-time multiplayer co-op building mod for **nEditor (OMSI 2)** powered by MelonLoader, allowing multiple map builders to create and edit the same map together simultaneously.

---

## Key Features

- **Main Menu Lobby (`F8` to toggle):**
  - Host or join a co-op session, select Map & Save together, and verify required `.sco`, `.sli`, and tree assets across all connected players before starting.
  - **Direct Map Download from Host:** Clients who don't have the selected map yet (or have an outdated version) can download the entire map folder directly from the host with live progress tracking.
  - **Missing-Asset Report (`MissingAssets_<MapName>.txt`):** Automatically lists missing objects, splines, and trees grouped by category and addon folder.
- **Multi-Client Presence & Team Tools:**
  - Color-coded 3D camera cubes with smooth 20 Hz interpolation, floating 3D name tags, view rays, live ping (`ms`), and one-click camera teleport (`TP`).
  - **3D Waypoint Pings (`F4` or `Alt + Middle Click`):** Highlight a spot in the 3D world for all players.
  - **Selection Locking & Activity Feed:** Prevents simultaneous edits on the same object/spline/crossing and lets you click recent changes to teleport straight to them.
- **Full Real-Time Editor Sync:**
  - **Objects, Trees & Splines:** Place, move, rotate, scale, replace, delete, split, cut, snap, and parent/attach objects and spline attachments with live 3D ghost previews.
  - **Terrain & Water:** Live terrain height sculpting, texture painting, whole-tile height tools, tile connection smoothing, water editing, and tile creation/deletion.
  - **Custom Shapes:** Creation, vertex editing, terrain fitting, and texture/UV sync.
  - **Crossings & Traffic Rules:** Live synchronization of crossing paths, traffic light timelines, speed limits, priorities, traffic densities, and `"SAVE CROSSING TO OMSI"`.
  - **Session Sync:** Synchronized **Undo / Redo**, **Save for All**, and **Export to OMSI 2**.
- **Built-in Auto-Updater:** Automatically checks GitHub Releases on startup and downloads new updates in the background.

---

## Installation

1. Download the latest **`nEditorCoop_Setup.zip`** (or go to **[Releases](../../releases)** to grab the latest `nEditorCoop.dll`).
2. Extract the archive and double-click **`Install_nEditorCoop.bat`** (it automatically detects your `nEditor` folder and installs MelonLoader, the mod, and the preconfigured auto-updater).
3. *(Optional)* If you have never run .NET 6 apps before, install the **Microsoft .NET 6.0 Desktop Runtime (x64)**.

### Troubleshooting: Windows Defender False Positive
Because MelonLoader injects DLLs (`winhttp.dll` and `nEditorCoop.dll`) into `nEditor.exe`, Windows Defender may falsely flag or quarantine them:
1. Open **Windows Security** -> **Virus & threat protection** -> **Manage settings**.
2. Scroll down to **Exclusions** -> **Add or remove exclusions** -> **+ Add an exclusion** -> **Folder**.
3. Select your `nEditor` folder (e.g., `...\Steam\steamapps\common\OMSI 2\nEditor`).
4. If Windows Defender already removed `winhttp.dll` or `nEditorCoop.dll`, re-run `Install_nEditorCoop.bat`.

---

## How to Play Together

1. **Connect via Virtual LAN:** Install a free Virtual LAN tool such as **Tailscale** or **Radmin VPN** and join the same network.
2. **Host:** Launch `nEditor.exe`, click **Create Lobby (Host)** in the Main Menu, choose your Map & Save, wait for everyone to show `Ready`, and click **Start Session**.
3. **Clients:** Launch `nEditor.exe`, enter your Player Name and the Host's VPN IP, and click **Join Lobby (Client)**.

---

## Hotkeys

| Key | Action |
| :--- | :--- |
| **`F8`** | Toggle Main Menu Co-op Lobby panel |
| **`F4`** / **`Alt + Middle Click`** | Place a 3D Waypoint Ping (`"Look here!"`) |
| **`F9`** | Quick Host (in-editor fallback) |
| **`F10`** | Quick Join (in-editor fallback) |
| **`F11`** | Disconnect |

