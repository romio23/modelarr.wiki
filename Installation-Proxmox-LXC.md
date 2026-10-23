# Installation: Proxmox LXC

🇳🇱 Nederlands: [Installatie: Proxmox LXC](NL-Installatie-Proxmox-LXC) · [Back to Home](Home)

An LXC is a lightweight container with its own Debian or Ubuntu. This guide is written for the template `debian-13-standard_13.6-1_amd64.tar.zst`; with Ubuntu the steps are the same. You run all commands as `root` in the console of the container.

**1. Create the container** (Proxmox → top right **Create CT**)

| Tab | Setting |
|---|---|
| General | Hostname `modelarr`, a root password. **Turn "Unprivileged container" off**; that lets you mount the NAS share later. |
| Template | `debian-13-standard_13.6-1_amd64.tar.zst` (or an Ubuntu template) |
| Disks | 10 GB or more. The database and thumbnails live here too (tens of thousands of thumbnails take a few GB). |
| CPU | 2 cores |
| Memory | **4096 MB**, swap 512 MB. With 2048 MB, memory fills up during the first scan of tens of thousands of models and the container starts swapping (slow, lots of disk activity). |
| Network | Bridge `vmbr0`, IPv4 via DHCP (give it a fixed address in your router) or a static IP |
| Confirm | Tick "Start after created" |

Did you already create the container with less memory? Increase it afterwards: container → **Resources → Memory → Edit**. That takes effect immediately; you do not have to reinstall anything.

**2. Allow SMB/CIFS.** Go to the container → **Options → Features → Edit**, tick **SMB/CIFS** and restart the container.

**3. Update and install tools** (console of the container, log in as `root`):

```
apt-get update && apt-get -y upgrade
apt-get install -y unzip cifs-utils
```

**4. Mount the NAS share.** First create a credentials file. Use an editor as below and not `printf`: a password containing `%` or `\` goes wrong that way. Watch the username: a typo gives "Permission denied".

```
mkdir -p /mnt/3d-modellen
cat > /root/.smbcred <<'EOT'
username=YOURUSERNAME
password=YOURPASSWORD
EOT
chmod 600 /root/.smbcred
echo '//192.168.1.10/3d /mnt/3d-modellen cifs credentials=/root/.smbcred,ro,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
systemctl daemon-reload
mount -a
ls /mnt/3d-modellen
```

The last command must show your folders. `ro` means read-only. If you want Modelarr to be allowed to rename files or move them to the trash, use `rw` and give the account write permission on the Synology.

Is there already a line for this share in `/etc/fstab` and do you want to change an option? Remove the old line (`nano /etc/fstab`), run `umount /mnt/3d-modellen` and then `mount -a`. `mount -o remount` does not work for CIFS options.

**5. Get the zip file into the container.** The easiest way is via the share: put `modelarr.zip` from your PC in a new folder `_install` on the share, and unpack it:

```
mkdir -p /root/inst && cd /root/inst
unzip /mnt/3d-modellen/_install/modelarr.zip
cd modelarr
```

Afterwards, remove the folder `_install` from the share again. Prefer no share? Turn on SSH in the container (`apt-get install -y openssh-server`, set `PermitRootLogin yes` in `/etc/ssh/sshd_config` and run `systemctl restart ssh`) and copy from your PC with `scp modelarr.zip root@<ip>:/root/`. Turn root login with a password off again afterwards.

**6. Install:**

```
sh install-lxc.sh
```

The script installs Python and the components, puts the program in `/opt/modelarr`, keeps your data in `/var/lib/modelarr` and creates a service that starts at boot. It takes a few minutes. The folder `/mnt/3d-modellen` from step 4 is the default `MODELS_DIR`. Check with:

```
systemctl status modelarr
hostname -I
```

**7. Open it.** Go to `http://<ip-of-the-container>:8765`. The first scan starts by itself. Follow the progress in the app, or in the console with `journalctl -u modelarr -f`.

**8. Set a backup folder.** Choose a place on another machine than the container, for example a second share on the NAS. On the NAS, create a shared folder `Backups` (with write permission for the same account) and mount it in the container:

```
mkdir -p /mnt/back-ups
echo '//192.168.1.10/Backups /mnt/back-ups cifs credentials=/root/.smbcred,rw,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
systemctl daemon-reload
mount -a
mkdir -p /mnt/back-ups/modelarr
```

Then put the folder in `/etc/modelarr.env` (open with `nano /etc/modelarr.env`):

```
BACKUP_DIR=/mnt/back-ups/modelarr
```

Run `systemctl restart modelarr`. You can also set the folder in the app (Settings → Media management → **Backup folder**); that setting takes precedence. Click **Back up now** and check whether a `library-….db` is in `Backups/modelarr` on the NAS.

Deliberately create the folder `/mnt/back-ups/modelarr` yourself, **while the share is mounted**. Modelarr does not create a missing backup folder itself. If the share is not mounted at startup (NAS still off), the folder does not exist, the backup fails with a clear message and a new attempt follows after an hour. That way your backups never silently end up on the container's own disk.

**9. Start at boot.** In Proxmox, set **Options → Start at boot** for the container to **Yes**. Also make a Proxmox backup of the container (Datacenter → Backup) if you want to be able to restore the whole installation.

**Updating:** put the new zip in the container (for example in `/root`) and run:

```
cd /opt/modelarr
sh update.sh --upgrade /root/modelarr.zip
```

The database and thumbnails are kept. Your existing `/etc/modelarr.env` is not overwritten: add `BACKUP_DIR` there yourself.

**Messages when mounting the share**

| Message | Cause and solution |
|---|---|
| `mount error(13): Permission denied` | The NAS refuses the login. Check with `cat -A /root/.smbcred` that there is no typo, space or odd character in it. As a test, type the password by hand: `mount -t cifs //192.168.1.10/3d /mnt/3d-modellen -o username=USERNAME,vers=3.0`. If that works, the mistake is in the credentials file. Otherwise: check that the account may use SMB on the Synology and has permissions on the share, and try `vers=3.1.1` or `vers=2.1`. |
| `mount error(22): Invalid argument` | Usually a duplicate or incorrect line in `/etc/fstab`, or `mount -o remount` on a CIFS mount. Remove the old line, `umount` and `mount -a`. |
| `Operation not permitted` | The SMB/CIFS feature is not turned on (step 2), or the container is unprivileged. |
| `mount: ... could not resolve address` | Check the IP address or name of the NAS and whether the container has network (`ping 192.168.1.10`). |
| The share is empty after a restart | The NAS was not on yet when the container started. Run `mount -a` and `systemctl restart modelarr`. |
