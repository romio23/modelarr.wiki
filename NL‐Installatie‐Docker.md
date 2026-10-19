# Installatie: Docker op Linux of pc

🇬🇧 English: [Installation: Docker on Linux or PC](Installation-Docker) · [Terug naar Home](NL-Home)

Voor een Linux-server of een VM met Docker, bijvoorbeeld Ubuntu of Debian.

1. **Docker installeren.** Volg de handleiding voor je systeem op https://docs.docker.com/engine/install/ (op Windows of macOS: Docker Desktop). Controleer met `docker compose version`.
2. **Modelarr uitpakken:**
   ```
   unzip modelarr.zip && cd modelarr
   ```
3. **Je gebruikers-ID opzoeken:** `id -u` en `id -g`. Zet die in `docker-compose.yml` bij `user:` (bijvoorbeeld `"1000:1000"`), zodat de app je bestanden kan lezen.
4. **De modelmap beschikbaar maken.** Staan je modellen op de server zelf, gebruik dan dat pad. Staan ze op een NAS, mount de share dan eerst op de host. Voorbeeld voor SMB in `/etc/fstab`, met een inlogbestand dat je zo maakt:
   ```
   apt-get install -y cifs-utils
   mkdir -p /mnt/3d
   cat > /root/.smbcred <<'EOT'
   username=GEBRUIKER
   password=WACHTWOORD
   EOT
   chmod 600 /root/.smbcred
   echo '//192.168.1.10/3d /mnt/3d cifs credentials=/root/.smbcred,ro,uid=1000,gid=1000,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
   systemctl daemon-reload && mount -a && ls /mnt/3d
   ```
   Haal `ro` weg als Modelarr bestanden mag hernoemen of naar de prullenbak verplaatsen. `uid=1000,gid=1000` moet overeenkomen met `user:` in je compose-bestand. Werkt het niet? Zie de tabel met meldingen bij de LXC-handleiding hieronder: de oorzaken zijn dezelfde.
5. **Een back-upmap kiezen** en maken, het liefst op een andere schijf of een NAS-share:
   ```
   mkdir -p /mnt/back-ups/modelarr
   ```
6. **`docker-compose.yml` aanpassen** (haal de `#` weg waar dat staat):
   ```yaml
   environment:
     - MODELS_DIR=/models
     - BACKUP_DIR=/backups
   volumes:
     - ./config:/config
     - /mnt/3d:/models                    # :ro als de app niets mag wijzigen
     - /mnt/back-ups/modelarr:/backups
   ```
7. **Starten:**
   ```
   docker compose up -d --build
   docker compose logs -f        # meekijken; stoppen met Ctrl+C
   ```
   Open `http://<ip-van-de-server>:8765`.
8. **Controleren:** Instellingen → Mediabeheer → **Nu back-uppen**, en kijk of er een `library-….db` in `/mnt/back-ups/modelarr` staat.

**Docker Desktop op Windows of macOS:** gebruik daar paden zoals `D:/3D:/models` en haal de regel `user:` weg. Op Windows is `start-windows.bat` (zie boven) meestal eenvoudiger en sneller.

**Bijwerken:** zie [Bijwerken](NL-Bijwerken). `update.sh` overschrijft je eigen `docker-compose.yml` niet: voeg bij een bestaande installatie de back-upregels zelf toe.
