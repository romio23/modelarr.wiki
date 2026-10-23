# Installation: Docker on Linux or PC

🇳🇱 Nederlands: [Installatie: Docker op Linux of pc](NL-Installatie-Docker) · [Back to Home](Home)

For a Linux server or a VM with Docker, for example Ubuntu or Debian.

1. **Install Docker.** Follow the guide for your system at https://docs.docker.com/engine/install/ (on Windows or macOS: Docker Desktop). Check with `docker compose version`.
2. **Unpack Modelarr:**
   ```
   unzip modelarr.zip && cd modelarr
   ```
3. **Look up your user ID:** `id -u` and `id -g`. Put them in `docker-compose.yml` at `user:` (for example `"1000:1000"`), so the app can read your files.
4. **Make the model folder available.** If your models are on the server itself, use that path. If they are on a NAS, mount the share on the host first. Example for SMB in `/etc/fstab`, with a credentials file you create like this:
   ```
   apt-get install -y cifs-utils
   mkdir -p /mnt/3d
   cat > /root/.smbcred <<'EOT'
   username=USERNAME
   password=PASSWORD
   EOT
   chmod 600 /root/.smbcred
   echo '//192.168.1.10/3d /mnt/3d cifs credentials=/root/.smbcred,ro,uid=1000,gid=1000,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
   systemctl daemon-reload && mount -a && ls /mnt/3d
   ```
   Remove `ro` if Modelarr may rename files or move them to the trash. `uid=1000,gid=1000` must match `user:` in your compose file. Does it not work? See the table of messages in the LXC guide below: the causes are the same.
5. **Choose a backup folder** and create it, preferably on another disk or a NAS share:
   ```
   mkdir -p /mnt/back-ups/modelarr
   ```
6. **Edit `docker-compose.yml`** (remove the `#` where shown):
   ```yaml
   environment:
     - MODELS_DIR=/models
     - BACKUP_DIR=/backups
   volumes:
     - ./config:/config
     - /mnt/3d:/models                    # :ro if the app must not change anything
     - /mnt/back-ups/modelarr:/backups
   ```
7. **Start:**
   ```
   docker compose up -d --build
   docker compose logs -f        # follow along; stop with Ctrl+C
   ```
   Open `http://<ip-of-the-server>:8765`.
8. **Check:** Settings → Media management → **Back up now**, and see whether a `library-….db` is in `/mnt/back-ups/modelarr`.

**Docker Desktop on Windows or macOS:** use paths like `D:/3D:/models` there and remove the `user:` line. On Windows, `start-windows.bat` (see above) is usually simpler and faster.

**Updating:** see [Updating](Updating). `update.sh` does not overwrite your own `docker-compose.yml`: on an existing installation, add the backup lines yourself.
