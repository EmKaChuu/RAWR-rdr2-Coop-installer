# RAWR – RedDead Advanced Web Relay

P2P story-mode co-op for Red Dead Redemption 2.

Play Red Dead Redemption 2 story mode with friends — no port forwarding or public IP required (works behind CGNAT). Join sessions using an invite code.

## Download

Get the standalone Windows installer from **[Releases](https://github.com/EmKaChuu/RAWR-rdr2-Coop-installer/releases/latest)**:

**[⬇ Download RAWR-Setup.exe](https://github.com/EmKaChuu/RAWR-rdr2-Coop-installer/releases/latest/download/RAWR-Setup.exe)** — RAWR 0.4.1 (Windows standalone installer, ~37 MB)

## Installation & Usage

1. Download and run **`RAWR-Setup.exe`** (single standalone executable — no ZIP extraction required).
   Windows SmartScreen may warn that the app is unsigned: click **More info** → **Run anyway**.
   Re-running setup automatically performs a clean uninstall of older RAWR files, stray ScriptHook DLLs, and legacy updater scripts before doing a fresh isolated install (while keeping your save backups and saved host history).
2. Pick your menu key (default **Numpad /**, secondary **Delete**) and click **Zainstaluj** (**Install**).
   RAWR installs exclusively into a single isolated `mods\rawr\` folder inside your game directory and creates a **Red Dead Coop** Desktop shortcut using the RDR2 icon. All players must run the same version.
3. Launch Co-op using the **Red Dead Coop** Desktop shortcut:
   - Opens the lightweight **`RAWRLauncher.exe`** window with quick pre-launch settings, theme selector (Graphite-Gold, Crimson, Light), and **in-app GitHub updates** (downloads & updates directly inside the launcher without popping up the installer again).
   - Click **Uruchom RDR2 Co-op** to stage the mod cleanly, minimize to the system tray while RDR2 runs, and automatically clean up all mod & session remnants back into `mods\rawr\` after exit — staying open so you can see confirmation that your game folder is clean for **Red Dead Online**.
4. Load a story-mode save — the game starts offline so nobody joins uninvited:
   - **Host:** open the RAWR menu → *Session* → *Start hosting session* (or *Reroll invite code* / *Allow guests to save my code*).
   - **Guest:** open the RAWR menu → *Session* → *Join by invite code* (`RAWR-` prefix & dashes auto-added; supports `Ctrl+V` paste) or *Rejoin last host* / *Recent hosts & friends*.

Press **Insert** to reload the mod. Use *Tools → Pack my logs for a bug report* to bundle all logs into a zip on your Desktop.

## License

Released under GPL-3.0 (see `LICENSE`). Not affiliated with Rockstar Games.
