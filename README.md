# Smash Bros Ultimate Broadcast Overlay

A lightweight, customizable Super Smash Bros. Ultimate scoreboard overlay for OBS Studio, controlled by a standalone Windows GUI (`gui.exe`) that syncs live via `data.json`.

## Features
- **Live Scoreboard Control:** Update team names, player tags, stocks, set wins, and team colors in real time.
- **Automated Stocks Taken Tracker:** Automatically increments when a player's stock drops by 1 and resets when a player's name changes (ideal for crew battles), with a toggle to hide/show on stream.
- **Dynamic Series & Set Diamonds:** Supports Best of 1, 3, 5 (or custom numbers) with vertical set-win diamonds and a visibility toggle for the series label.
- **Character Splash Presets:** Searchable SSBU roster dropdown with pre-configured Y-offset and zoom framing for every fighter.
- **League & Team Logos:** Built-in support for NACE/GLEC logos, custom team logos, and quick side-swapping.

---

## Setup & Installation

### 1. Download the Overlay Files
1. Click the green **Code** button at the top of this repository and select **Download ZIP**.
2. Extract the ZIP folder to a permanent location on your PC.

### 2. Download `gui.exe` from Releases
1. Go to the **Releases** section on the right sidebar of this GitHub page.
2. Under the latest release's **Assets**, download **`gui.exe`**.
3. Move `gui.exe` into the extracted overlay folder (in the same folder as `index.html`).

### 3. Add the Overlay to OBS Studio
1. In OBS Studio, add a new **Browser** source.
2. Check **Local file** and browse to `index.html` inside your extracted folder.
3. Set the **Width** to `1920` and **Height** to `1080` (or match your canvas resolution) and click **OK**.

### 4. Run the Controller
Double-click **`gui.exe`** to launch the controller. Any changes you make will automatically save to `data.json` and update OBS in real time.

> **Note:** Because `gui.exe` is an unsigned executable, Windows SmartScreen may show a warning on the first launch. Click **More info** → **Run anyway**.

---

## Running from Source (Optional)
If you prefer to run the Python script directly instead of using `gui.exe`:
```powershell
py gui.py
