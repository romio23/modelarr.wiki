# Moving and migrating

🇳🇱 Nederlands: [Verhuizen en migreren](NL-Verhuizen-en-migreren) · [Back to Home](Home)

The app only knows a folder under the path as it sees it itself: `\\192.168.1.5\3d` on Windows, but `/models` in Docker (to which you yourself link `/volume1/3d` via `/volume1/3d:/models`).
The Synology path `/volume1/3d` therefore never appears in the app. All paths in the database are therefore different per platform; the rest (thumbnails as ordinary PNG files, categories, notes, print log, accounts) is the same everywhere.
- **Simplest:** run one instance (for example Docker on the NAS) and use the browser on your Windows PC. Then there is one database and you do not have to move anything. "Open in Bambu Studio" works from your PC too.
- **Moving an existing library** (for example from Windows to Docker): stop both, copy `library.db` and the `thumbs` folder from the `config` folder to the `config` volume of the new place and start the app.
  The old root then shows as "not reachable" (nothing is removed). Under Settings → Media management, choose **Change path** for that root and enter the path as the new place sees it (for example `/models/10 inch rack`).
  The app shows how many files it finds there and asks for confirmation. All models keep their categories, notes, favorites, print log and thumbnails, including the own captures. Slashes are converted automatically (`\` to `/` and back).
- **Has the new place already scanned the folder** (for example via `MODELS_DIR`)? Then the same files are in there twice. Give the old root the same path under **Change path**: the app merges them and the models with your data replace the fresh duplicate entries.
- **Modification times:** Windows (SMB) and Linux sometimes round the modification time of a file slightly differently. The app therefore lets differences of up to 2 seconds pass and does not regenerate thumbnails.
- **Do not:** run two instances on the same database, or put the database on a network share. Keep the database local to the app. If Spoolman is on `localhost`, change the address under Settings → General.
