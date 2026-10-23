# Printers, platen en slicers

🇬🇧 English: [Printers, plates and slicers](Printers-and-Slicers) · [Terug naar Home](NL-Home)

## Printers en "past dit op mijn printer?"

Onder Instellingen → Printers voer je je printers in met de bedgrootte (X, Y, Z in mm); er zijn voorinstellingen voor Bambu Lab
(A1 mini, A1, P1P, P1S, X1 Carbon, P2S, H2S; controleer de maten altijd met je eigen printer, de H2D ontbreekt omdat bronnen verschillen).
Elk model toont dan "Past op: ✓ P1S · ✗ A1 mini" en in de bibliotheek is er een filter "Past op …". Een model mag 90° gedraaid worden;
de controle gebruikt de afmetingen van het hele model, bij een 3MF met meerdere onderdelen dus van de hele indeling.

## Meerdere platen (Bambu Studio / OrcaSlicer)

Heeft een 3MF meerdere platen, dan verschijnen in de viewer tabbladen "Alles / Plaat 1 / Plaat 2 …" en kun je het printlogboek per plaat bijhouden.
PrusaSlicer-bestanden hebben geen platen.

## Zip-bestanden

Modellen in zip-bestanden worden doorzocht en gepreviewd zonder uitpakken (alleen dat ene onderdeel wordt tijdelijk uitgepakt). Ze staan in de
bibliotheek met het label ZIP, met thumbnail, afmetingen, categorieën, notities en meedoen in de dubbelencheck (ook tegen losse kopieën).
Een zip die je verplaatst of hernoemt behoudt zijn modellen; wijzigt de zip, dan blijven bestaande onderdelen hun categorieën houden.
Beperkingen: alleen `.zip` (geen rar/7z), onderdelen groter dan `MAX_FILE_MB` worden overgeslagen, en een onderdeel uit een zip kun je niet
hernoemen of naar de prullenbak verplaatsen (wel de weergavenaam wijzigen). Uitzetten kan onder Mediabeheer; dan verdwijnen die modellen uit de bibliotheek.

## Openen in je slicer

- **Openen in Bambu Studio** (of OrcaSlicer / PrusaSlicer, te kiezen onder Algemeen): de app maakt een tijdelijke, ondertekende downloadlink (10 minuten, zonder
  wachtwoord in de link) en geeft die door aan de slicer, die het bestand zelf ophaalt. Het adres van de app moet dus vanaf je computer bereikbaar zijn.
  Of Bambu Studio zo'n adres op je lokale netwerk accepteert, is niet te testen zonder de slicer; werkt het niet, gebruik dan Download of de volgende optie.
- **Openen met standaardprogramma**: verschijnt alleen als je browser op dezelfde computer draait als de app (bijv. de Windows-versie); het bestand gaat dan
  open met het programma dat Windows/macOS daarvoor kiest.
