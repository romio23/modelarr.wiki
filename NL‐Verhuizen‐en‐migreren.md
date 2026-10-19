# Verhuizen en migreren

🇬🇧 English: [Moving and migrating](Moving-and-Migrating) · [Terug naar Home](NL-Home)

De app kent een map alleen onder het pad zoals hij het zelf ziet: `\\192.168.1.5\3d` op Windows, maar `/models` in Docker (waar je zelf `/volume1/3d` aan koppelt via `/volume1/3d:/models`).
Het Synology-pad `/volume1/3d` komt dus nooit in de app voor. Alle paden in de database zijn daarom per platform anders; de rest (thumbnails als gewone PNG-bestanden, categorieën, notities, printlogboek, accounts) is overal hetzelfde.
- **Meest eenvoudig:** laat één exemplaar draaien (bijvoorbeeld Docker op de NAS) en gebruik de browser op je Windows-pc. Dan is er één database en hoef je niets te verhuizen. "Openen in Bambu Studio" werkt ook vanaf je pc.
- **Een bestaande bibliotheek verhuizen** (bijvoorbeeld van Windows naar Docker): stop beide, kopieer `library.db` en de map `thumbs` uit de map `config` naar het `config`-volume van de nieuwe plek en start de app.
  De oude root staat dan als "niet bereikbaar" (er wordt niets verwijderd). Kies bij die root onder Instellingen → Mediabeheer **Pad wijzigen** en geef het pad zoals de nieuwe plek het ziet (bijvoorbeeld `/models/10 inch rack`).
  De app toont hoeveel bestanden hij daar vindt en vraagt om bevestiging. Alle modellen houden hun categorieën, notities, favorieten, printlogboek en thumbnails, ook de eigen opnames. Schuine strepen worden automatisch omgezet (`\` naar `/` en terug).
- **Heeft de nieuwe plek de map al gescand** (bijvoorbeeld via `MODELS_DIR`)? Dan staan dezelfde bestanden er twee keer in. Geef de oude root bij **Pad wijzigen** hetzelfde pad: de app voegt ze samen en de modellen met je gegevens vervangen de verse dubbele ingangen.
- **Wijzigingstijden:** Windows (SMB) en Linux ronden de wijzigingstijd van een bestand soms net anders af. De app laat verschillen tot 2 seconden daarom door en maakt geen thumbnails opnieuw.
- **Niet doen:** twee exemplaren op dezelfde database laten draaien, of de database op een netwerkshare zetten. Houd de database lokaal bij de app. Staat Spoolman op `localhost`, pas dan het adres onder Instellingen → Algemeen aan.
