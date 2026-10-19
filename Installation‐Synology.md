# Installation: Docker on a Synology

🇳🇱 Nederlands: [Installatie: Docker op een Synology](NL-Installatie-Synology) · [Back to Home](Home)

Written for DSM 7.2 and Container Manager; not tried on every DSM version. The names of menus can differ slightly per version.

**Preparation**

1. Install **Container Manager** from the Package Center.
2. Make sure you have three folders (Control Panel → Shared Folder):
   - your model folder, for example `3D` (path `/volume1/3D`);
   - a folder for the program, for example the shared folder `docker` with the folder `modelarr` inside it (path `/volume1/docker/modelarr`);
   - a folder for the backups, for example the shared folder `Backups` with the folder `modelarr` inside it (path `/volume1/Backups/modelarr`). Preferably choose another volume or an external disk for this, so a backup is not on the same disk as the original.
3. Look up the user ID that Modelarr will use. Turn on SSH (Control Panel → Terminal & SNMP), log in and type `id yourusername`. Note the `uid` and `gid` (for example `1026` and `100`).
4. Give that user permissions (Control Panel → Shared Folder → the folder → Edit → Permissions):
   - model folder: **read**; only **read/write** if you want Modelarr to rename files or move them to the trash;
   - `docker`: **read/write** (the database and thumbnails go in `docker/modelarr/config`);
   - `Backups`: **read/write**.

**Installing**

5. Upload `modelarr.zip` with File Station to `docker/modelarr` and choose right-click → **Extract**. The file `docker-compose.yml` must be directly in `/volume1/docker/modelarr`. If it ended up in an extra folder `modelarr`, move the contents up one level.
6. Open `docker-compose.yml` and change it (remove the `#` where shown):

   ```yaml
   user: "1026:100"                 # uid:gid from step 3
   environment:
     - TZ=Europe/Amsterdam
     - MODELS_DIR=/models
     - BACKUP_DIR=/backups          # the daily backups go here
     - THUMB_WORKERS=3              # DS423: 3 is safe
   volumes:
     - ./config:/config
     - /volume1/3D:/models          # add :ro if the app must not change anything
     - /volume1/Backups/modelarr:/backups
   ```

7. Open Container Manager → **Project** → **Create**. Give it the name `modelarr`, choose `/volume1/docker/modelarr` as the path and let DSM use the existing `docker-compose.yml`. Building and starting takes a few minutes. Via SSH this works too: `cd /volume1/docker/modelarr && sudo docker compose up -d --build`.
8. Open `http://<ip-of-the-nas>:8765`. Because of `MODELS_DIR=/models` your model folder is already a root folder and the first scan starts. With tens of thousands of models this takes hours, mostly the thumbnails; see [Faster thumbnails (NAS)](Thumbnails-and-File-Types).
9. Create an account (Settings → Users) if you also use Modelarr from outside your own device.

**Checking**

- Settings → Media management → **Backup folder** shows `/backups`. Click **Back up now** and check in File Station whether a `library-….db` is in `Backups/modelarr`.
- If you see the message "Backup folder is not writable", give the user from step 3 write permission on `Backups`.
- Also put your backup folder in a Hyper Backup task to an external disk or the cloud, so you do not have a backup that only exists on the NAS itself.

**Updating:** see [Updating](Updating). Note: `update.sh` does not overwrite your own `docker-compose.yml`. If Modelarr is already running, add the `BACKUP_DIR` line and the `/backups` volume yourself and rebuild.
