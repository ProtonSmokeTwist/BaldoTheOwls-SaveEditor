# BaldoTheOwls‑SaveEditor

<div align="center">
 <a href="https://github.com/WidowChamber/GFDG/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/STATUS-VERIFIED-0284c7?style=for-the-badge&logo=checkmarx&logoColor=white&labelColor=161b22" alt="STATUS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-ea580c?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-4f46e5?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

Welcome to **BaldoTheOwls‑SaveEditor**, a dedicated, open‑source utility designed to give players of *Baldo: The Guardian Owls* full, safe, and convenient control over their game save files. Whether you want to experiment with character progression, adjust inventory quantities, or simply back up and restore your progress, this tool provides a clean, intuitive graphical interface that works across Windows, macOS, and Linux. The project follows modern development practices, includes comprehensive documentation, and is actively maintained by a community of enthusiasts who value stability, transparency, and ease of use.

---

## Overview

*BaldoTheOwls‑SaveEditor* reads the binary save format used by the game, presents the data in a human‑readable form, and writes any modifications back to a valid file without corrupting the original structure. All operations are performed locally; the application never contacts external servers, ensuring your privacy and the integrity of your game data. The editor is built with **Electron** and **React**, leveraging TypeScript for type safety and maintainability. It ships with a portable binary distribution, so no additional runtime installations are required.

Key design goals include:

* **Safety first** – the editor validates every change against the game's schema before saving, preventing malformed files.
* **Cross‑platform support** – a single codebase runs on the three major desktop operating systems.
* **Extensibility** – a plugin system allows contributors to add new editing panels or custom validation rules.
* **Open transparency** – the source code is fully available under the MIT License, enabling community audits and contributions.

---

## Key Features

- **Full Save Inspection** – View every field stored in a save file, including player statistics, quest progress, inventory items, equipment, and unlocked abilities.
- **Selective Editing** – Modify only the sections you need; the UI groups data logically (e.g., *Character*, *Inventory*, *World State*).
- **Batch Operations** – Apply the same change to multiple items (e.g., set all potion quantities to a desired amount) with a single click.
- **Undo/Redo Stack** – All modifications are tracked, allowing you to revert or reapply changes before committing them.
- **Automatic Backup** – When a file is opened, the editor creates a timestamped backup in a hidden folder (`.baldo_backups`) to protect against accidental loss.
- **Import/Export Profiles** – Save a collection of edits as a JSON profile and re‑apply it to other save files, streamlining testing or sharing configurations.
- **Checksum Verification** – The editor computes and validates the internal checksum used by the game, guaranteeing that edited files will be accepted.
- **Dark/Light Theme** – Choose the visual style that best fits your workflow; the theme preference is persisted across sessions.
- **Localization Ready** – All UI strings are externalized, making it straightforward to add translations for additional languages.
- **Plugin Architecture** – Write custom panels in JavaScript/TypeScript and drop them into the `plugins` directory to extend functionality without modifying core code.

---

## Configuration

### Prerequisites

| Platform | Requirement |
|----------|-------------|
| Windows 10 / 11 | No additional software required. |
| macOS 10.15 + | No additional software required. |
| Linux (glibc 2.17+) | Requires `libX11` and `libGL` for the Electron runtime (most distributions provide these by default). |

### Installation

1. **Download** the appropriate archive for your operating system from the releases page.
2. Extract the archive to a location of your choice (e.g., `C:\Games\BaldoEditor`, `/opt/baldo-editor`, or `~/baldo-editor`).
3. On macOS, you may need to right‑click the `BaldoTheOwls‑SaveEditor.app` bundle and select **Open** the first time to utility Gatekeeper warnings.
4. On Linux, ensure the main executable (`BaldoTheOwls‑SaveEditor`) has the executable bit set:
   ```bash
 chmod +x BaldoTheOwls‑SaveEditor
   ```

### Optional Settings

The editor reads a configuration file named `config.json` located in the same directory as the executable. The file is optional; if it does not exist, default settings are applied. Example configuration:

```json
{
 "autoBackup": true,
 "backupRetentionDays": 30,
 "defaultTheme": "dark",
 "language": "en",
 "pluginDirectory": "plugins"
}
```

- **autoBackup** – When `true`, a backup is created each time a save file is opened.
- **backupRetentionDays** – Backups older than this number of days are automatically pruned on startup.
- **defaultTheme** – Accepts `"dark"` or `"light"`.
- **language** – ISO‑639‑1 code for UI language (e.g., `"en"`, `"de"`).
- **pluginDirectory** – Relative path to the folder where plugins are loaded from.

You can edit this file with any text editor; the application will reload the configuration on next launch.

---

## Usage Steps

### 1. Launch the Application

Run the `BaldoTheOwls‑SaveEditor` executable. The main window will appear with a clean toolbar and a file‑selection pane.

### 2. Open a Save File

* Click **File → Open** or use the shortcut **Ctrl + O** (⌘ + O on macOS).
* Navigate to the directory where *Baldo: The Guardian Owls* stores its saves. By default:
 * **Windows:** `%USERPROFILE%\AppData\LocalLow\Baldo\SavedGames\`
 * **macOS:** `~/Library/Application Support/com.baldo.game/SavedGames/`
 * **Linux:** `~/.local/share/baldo/SavedGames/`
* Select the desired `.sav` file and confirm.

The editor will parse the file, display a progress indicator, and then populate the UI with the extracted data.

### 3. Explore the Data

The left‑hand navigation tree groups information into logical categories:

* **Player** – Level, experience, health, mana, skill points.
* **Inventory** – List of items, stack sizes, durability, rarity.
* **Equipment** – Currently equipped weapons, armor, accessories.
* **Quests** – Active, completed, and failed quests with progress markers.
* **World** – Unlocked regions, discovered secrets, NPC relationships.

Click any node to view and edit its properties in the right‑hand panel. Fields are typed (numeric fields use spinners, boolean values use toggles, enumerations use dropdowns) to minimise input errors.

### 4. Make Changes

* Edit a value directly in the field, or use the **+ / –** buttons for incremental adjustments.
* For bulk operations, select multiple items (Shift‑click or Ctrl‑click) and choose an action from the **Batch** menu.
* The **Undo** button (or **Ctrl + Z**) reverts the most recent change; **Redo** restores it.

All pending changes are highlighted in orange. Hovering over a highlighted field reveals a tooltip describing the modification.

### 5. Validate & Save

* Click **Validate** in the toolbar to run a full schema check. Any issues are listed with line numbers and suggested fixes.
* Once validation passes, press **File → Save** (or **Ctrl + S**) to write the modifications back to the original file.
* If you prefer to keep the original untouched, choose **File → Save As…** and specify a new filename.

A confirmation dialog shows the checksum that will be stored, ensuring the game will accept the edited file.

### 6. Use Profiles (Optional)

* After completing a set of edits, select **File → Export Profile** to store the changes as a JSON file.
* Later, open another save file and choose **File → Import Profile** to apply the same modifications automatically.
* Profiles can be shared with teammates, allowing consistent testing environments.

### 7. Exit

Close the window or select **File → Quit**. If any unsaved changes exist, the editor will prompt you to save, discard, or cancel the exit.

---
