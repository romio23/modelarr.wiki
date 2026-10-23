# Installatie: Docker op een Synology

🇬🇧 English: [Installation: Docker on a Synology](Installation-Synology) · [Terug naar Home](NL-Home)

Geschreven voor DSM 7.2 en Container Manager; niet op elke DSM-versie uitgeprobeerd. De namen van menu's kunnen per versie iets verschillen.

**Voorbereiding**

1. Installeer **Container Manager** via het Pakketcentrum.
2. Zorg voor drie mappen (Configuratiescherm → Gedeelde map):
   - je modelmap, bijvoorbeeld `3D` (pad `/volume1/3D`);
   - een map voor het programma, bijvoorbeeld de gedeelde map `docker` met daarin de map `modelarr` (pad `/volume1/docker/modelarr`);
   - een map voor de back-ups, bijvoorbeeld de gedeelde map `Backups` met daarin de map `modelarr` (pad `/volume1/Backups/modelarr`). Kies hiervoor bij voorkeur een ander volume of een externe schijf, zodat een back-up niet op dezelfde schijf staat als het origineel.
3. Zoek het gebruikers-ID op dat Modelarr gebruikt. Zet SSH aan (Configuratiescherm → Terminal & SNMP), log in en typ `id jouwgebruiker`. Noteer `uid` en `gid` (bijvoorbeeld `1026` en `100`).
4. Geef die gebruiker rechten (Configuratiescherm → Gedeelde map → de map → Bewerken → Machtigingen):
   - modelmap: **lezen**; alleen **lezen/schrijven** als je Modelarr bestanden wilt laten hernoemen of naar de prullenbak laten verplaatsen;
   - `docker`: **lezen/schrijven** (de database en thumbnails komen in `docker/modelarr/config`);
   - `Backups`: **lezen/schrijven**.

**Installeren**

5. Upload `modelarr.zip` met File Station naar `docker/modelarr` en kies rechtermuisknop → **Uitpakken**. Het bestand `docker-compose.yml` moet direct in `/volume1/docker/modelarr` staan. Staat het in een extra map `modelarr`, verplaats dan de inhoud één niveau omhoog.
6. Open `docker-compose.yml` en pas aan (haal de `#` weg waar dat staat):

   ```yaml
   user: "1026:100"                 # uid:gid uit stap 3
   environment:
     - TZ=Europe/Amsterdam
     - MODELS_DIR=/models
     - BACKUP_DIR=/backups          # hier komen de dagelijkse back-ups
     - THUMB_WORKERS=3              # DS423: 3 is veilig
   volumes:
     - ./config:/config
     - /volume1/3D:/models          # zet :ro erachter als de app niets mag wijzigen
     - /volume1/Backups/modelarr:/backups
   ```

7. Open Container Manager → **Project** → **Aanmaken**. Geef de naam `modelarr`, kies als pad `/volume1/docker/modelarr` en laat DSM het bestaande `docker-compose.yml` gebruiken. Bouwen en starten duurt een paar minuten. Via SSH kan het ook: `cd /volume1/docker/modelarr && sudo docker compose up -d --build`.
8. Open `http://<ip-van-de-nas>:8765`. Door `MODELS_DIR=/models` staat je modelmap er al als root folder in en begint de eerste scan. Bij tienduizenden modellen kost dat uren, vooral de thumbnails; zie [Sneller thumbnails maken (NAS)](NL-Thumbnails-en-bestandstypen).
9. Maak een account aan (Instellingen → Gebruikers) als je Modelarr ook buiten je eigen apparaat gebruikt.

**Controleren**

- Instellingen → Mediabeheer → **Back-upmap** laat `/backups` zien. Klik op **Nu back-uppen** en kijk in File Station of er een `library-….db` in `Backups/modelarr` staat.
- Staat er een melding "Back-upmap is niet beschrijfbaar", geef dan de gebruiker uit stap 3 schrijfrechten op `Backups`.
- Zet je back-upmap ook in een Hyper Backup-taak naar een externe schijf of cloud, zodat je geen back-up hebt die alleen op de NAS zelf staat.

**Bijwerken:** zie [Bijwerken](NL-Bijwerken). Let op: `update.sh` overschrijft je eigen `docker-compose.yml` niet. Heb je Modelarr al draaien, voeg dan de regels `BACKUP_DIR` en het volume `/backups` zelf toe en bouw opnieuw.
