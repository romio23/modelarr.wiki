# Installation: Windows

🇳🇱 Nederlands: [Installatie: Windows](NL-Installatie-Windows) · [Back to Home](Home)

1. Install Python 3.10+ from python.org (tick "Add python.exe to PATH").
2. Open `start-windows.bat` with Notepad and fill in `MODELS_DIR` (e.g. `D:\3D` or `\\nas\models`). Then double-click it.
   The first time, the components are installed; the browser opens by itself at http://127.0.0.1:8765.
3. Start automatically at login: `autostart-aan.bat` (turn off with `autostart-uit.bat`).

Network shares: use a UNC path (`\\nas\models`: server *and* share) instead of a drive letter; a scheduled task does not always see mapped drive letters.
You can type or paste such a path, including the quotes from "Copy as path" in File Explorer: in the folder picker, or directly in the field under Settings → Media management.
If a share is already mapped to a drive letter, the folder picker shows the matching network path and you can choose it with one click.
The Windows account the app runs under must have access to the share. If the share asks for credentials, store them in Windows: `cmdkey /add:nas /user:username /pass:password`.
If you want to open the app from other devices, set `HOST=0.0.0.0` *and* create an account (Settings → Users); Windows then asks for firewall permission.
Database, thumbnails and logs are in the `config` folder next to the app. If you want the daily backups on another disk, set `BACKUP_DIR` in `start-windows.bat` or set the folder under Settings → Media management (see [Backups](Backups)). Not tested on Windows by the developer: report problems with the log file `config\modelarr.log`.
