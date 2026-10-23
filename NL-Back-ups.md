# Back-ups

🇬🇧 English: [Backups](Backups) · [Terug naar Home](NL-Home)

Elke dag maakt Modelarr een kopie van `library.db`. Je bepaalt zelf **waar** die komt, en de back-ups gaan altijd naar die map.

**De map instellen** (kies één van de twee):
- In de app: Instellingen → Mediabeheer → **Back-upmap**. Typ een volledig pad zoals de app het ziet (`/backups`, `/mnt/back-ups/modelarr` of `D:\Back-ups\Modelarr`), of kies een map met **Kiezen…**. De app controleert of hij in de map kan schrijven en maakt meteen een eerste back-up, zodat je direct ziet dat het werkt.
- Met de omgevingsvariabele `BACKUP_DIR` (in `docker-compose.yml`, `/etc/modelarr.env` of `start-windows.bat`). Dat is de standaard; de instelling in de app gaat voor. Maak je het veld in de app leeg, dan geldt weer `BACKUP_DIR`.
- Zonder beide: de map `backups` in je config-map.

Kies bij voorkeur een map **buiten** de config-map, op een andere schijf of op de NAS: een back-up die op dezelfde schijf staat als het origineel, valt samen met die schijf weg. In Docker is het pad een pad in de container: koppel de map als volume (`/mnt/back-ups/modelarr:/backups`) en gebruik `/backups`.

**Gedrag:**
- Altijd in de gekozen map. Is die niet bereikbaar (bijvoorbeeld een NAS die uit staat of een share die niet gekoppeld is), dan mislukt de back-up met een melding in Instellingen → Mediabeheer en onder Systeem → Taken, en volgt na een uur een nieuwe poging. De app schrijft **nooit stilletjes naar een andere map**.
- Een ontbrekende map wordt niet door de geplande back-up aangemaakt, zodat er geen lege map op de verkeerde schijf ontstaat. Maak de map zelf aan, terwijl de share gekoppeld is. Alleen als je de map in de app invult, wordt hij zo nodig aangemaakt. De standaardmap `config/backups` maakt zichzelf aan.
- Staat de back-upmap binnen een root folder, laat de mapnaam dan met een punt beginnen (bijvoorbeeld `/mnt/3d-modellen/.back-ups`): zulke mappen worden niet gescand. De mapkiezer bij **Kiezen…** toont mappen met een punt wél; je kunt het pad ook gewoon intypen. Een nieuwe map wordt aangemaakt als het pad bestaat en je er mag schrijven. Is de share alleen-lezen (`ro`) gekoppeld of mag het account er niet schrijven, dan krijg je "niet beschrijfbaar".
- Een back-up wordt eerst als tijdelijk bestand weggeschreven en pas daarna hernoemd. Een verbinding die halverwege wegvalt, laat dus nooit een halve back-up achter die voor echt kan doorgaan. De database wordt eerst lokaal gekopieerd, zodat SQLite nooit direct op een netwerkshare schrijft.
- Het aantal bewaarde back-ups stel je in bij Instellingen → Mediabeheer (standaard 7). De oudste in die map worden opgeruimd; andere bestanden in de map blijven onaangeroerd.
- Handmatig kan met **Nu back-uppen** (Instellingen → Mediabeheer) of onder Systeem → Taken.
- Optioneel (Instellingen → Mediabeheer) gaan de thumbnails mee als `library-<datum>-thumbs.zip`.

In de database staat alles wat de app van je modellen weet (categorieën, notities, favorieten...), plus de inlog en API-sleutel: behandel een back-up als gevoelig. Je modelbestanden en je compose-bestand zitten er niet in.

**Terugzetten:** stop de app, kopieer de gewenste back-up naar `library.db` in de config-map en verwijder `library.db-wal` en `library.db-shm` als die er staan. Start de app weer.
- Docker: `docker compose stop`, kopieer naar `config/library.db`, `docker compose start`.
- LXC: `systemctl stop modelarr`, `cp /mnt/back-ups/modelarr/library-<datum>.db /var/lib/modelarr/library.db`, `rm -f /var/lib/modelarr/library.db-wal /var/lib/modelarr/library.db-shm`, `systemctl start modelarr`.
- Windows: sluit de app, kopieer naar `config\library.db`, start de app.

Wil je ook de thumbnails terug, pak dan het bijbehorende zip-bestand uit in de map `thumbs` van de config-map. Doe je dat niet, dan is dat geen probleem: bij het opstarten (en na elke scan) controleert de app of elke thumbnail bestaat en bij het juiste model hoort, en laat ontbrekende of verkeerde thumbnails vanzelf opnieuw maken. Eigen opnames uit de viewer gaan alleen terug als je de thumbnails uit de back-up uitpakt.

Zet de back-upmap ook in een back-up buiten het huis (bijvoorbeeld Hyper Backup op een Synology): een back-up die op dezelfde locatie staat als het origineel, helpt niet bij brand of diefstal.
