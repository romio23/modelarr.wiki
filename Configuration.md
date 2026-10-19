# Configuration

🇳🇱 Nederlands: [Configuratie](NL-Configuratie) · [Back to Home](Home)

| Variable | Default | Meaning |
|---|---|---|
| `MODELS_DIR` | – | Default root folder(s), comma-separated |
| `CONFIG_DIR` | `/config` (Docker) | Database, thumbnails and settings |
| `PORT` / `HOST` | `8765` / `0.0.0.0` | Port and bind address |
| `AUTH_USER` / `AUTH_PASS` | – | Creates an administrator account at first start (if there are no accounts yet) |
| `MAX_FILE_MB` | `400` | Larger files do not get a thumbnail |
| `YIELD_TO_USERS` | `1` | `0` = the background task never pauses when you use the app |
| `BACKUP_DIR` | `<config>/backups` | Folder for the daily backups (see [Backups](Backups)); the setting in the app takes precedence |
| `ALLOW_ORGANIZE` | – | `1` = allow renaming/moving for the roots from `MODELS_DIR` (by default index only) |

Other settings (scan interval, extensions, thumbnail size, extra root folders, authentication,
API key) are in the app under **Settings**.
