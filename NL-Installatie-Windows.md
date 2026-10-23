# Installatie: Windows

🇬🇧 English: [Installation: Windows](Installation-Windows) · [Terug naar Home](NL-Home)

1. Installeer Python 3.10+ van python.org (vink "Add python.exe to PATH" aan).
2. Open `start-windows.bat` met Kladblok en vul `MODELS_DIR` in (bijv. `D:\3D` of `\\nas\modellen`). Daarna dubbelklikken.
   De eerste keer worden de onderdelen geïnstalleerd; de browser opent vanzelf op http://127.0.0.1:8765.
3. Automatisch starten bij inloggen: `autostart-aan.bat` (uitzetten met `autostart-uit.bat`).

Netwerkshares: gebruik een UNC-pad (`\\nas\modellen`: server én share) in plaats van een stationsletter; een geplande taak ziet gekoppelde stationsletters niet altijd.
Je kunt zo'n pad typen of plakken, ook met de aanhalingstekens van "Kopiëren als pad" in Verkenner: in de mapkiezer, of direct in het veld onder Instellingen → Mediabeheer.
Staat een share al gekoppeld aan een stationsletter, dan toont de mapkiezer het bijbehorende netwerkpad en kun je dat met één klik kiezen.
Het Windows-account waaronder de app draait moet toegang tot de share hebben. Vraagt de share om inloggegevens, sla ze dan op in Windows: `cmdkey /add:nas /user:gebruiker /pass:wachtwoord`.
Wil je de app vanaf andere apparaten openen, zet dan `HOST=0.0.0.0` én een account (Instellingen → Gebruikers); Windows vraagt dan om firewall-toestemming.
Database, thumbnails en logs staan in de map `config` naast de app. Wil je de dagelijkse back-ups op een andere schijf, zet dan `BACKUP_DIR` in `start-windows.bat` of stel de map in bij Instellingen → Mediabeheer (zie [Back-ups](NL-Back-ups)). Niet getest op Windows door de ontwikkelaar: meld problemen met het logbestand `config\modelarr.log`.
