# Thumbnails en bestandstypen

🇬🇧 English: [Thumbnails and file types](Thumbnails-and-File-Types) · [Terug naar Home](NL-Home)

## Thumbnails

- **3MF, FCStd en G-code:** de ingebouwde afbeelding van het bestand wordt gebruikt als die er is (bijv. het plaatbeeld van Bambu Studio);
  anders rendert de app zelf. Via Instellingen kun je altijd zelf laten renderen.
- **Eigen opname:** draai een model in het detailvenster en kies "Weergave als thumbnail". Dat blijft staan tot je "Thumbnail opnieuw" kiest
  of het bestand verandert.
- **Rustig op een NAS:** de achtergrondtaak draait met lage prioriteit, wacht even als je de app gebruikt, kan een pauze tussen
  thumbnails inlassen en kan onder Activiteit → Wachtrij gepauzeerd worden.

## Meer bestandstypen

Naast de modelformaten met preview worden standaard ook CAD- en projectbestanden geïndexeerd (STEP, F3D, Blender, SketchUp, SolidWorks,
FBX, DXF...). Die staan zonder 3D-preview in de bibliotheek, zijn doorzoekbaar en doen mee in de dubbelencheck.
Zip, rar en 7z staan niet standaard aan: voeg ze toe onder Instellingen → Mediabeheer → Bestandsextensies als je pakketten als geheel wilt catalogiseren.

## 3MF-informatie

Uit 3MF-bestanden worden titel, ontwerper, programma, licentie en aanmaakdatum gelezen, plus (als aanwezig) printer, laaghoogte,
nozzle, filamenttype en bij Bambu Studio ook printtijd en filamentverbruik. Zichtbaar in het detailvenster en doorzoekbaar.

## Formaten

Thumbnails en 3D-weergave: STL, 3MF (incl. slicer-bestanden en meerdere platen), OBJ, PLY, GLB/GLTF.
OBJ/GLB/GLTF worden als Y-up gelezen, STL/3MF/PLY als Z-up.

## Sneller thumbnails maken (NAS)

Thumbnails worden op de achtergrond gemaakt. Op een trage NAS kan dat met tienduizenden bestanden uren tot dagen duren. Drie knoppen:

- `THUMB_WORKERS=3` (omgevingsvariabele, standaard 1): meerdere thumbnails tegelijk. Op een DS423 (4 cores, 2 GB RAM) is 3 veilig; hoger heeft weinig zin en kost geheugen.
- `THUMB_MEM_MB=4096` (standaard 4096, 0 = geen limiet): geheugenlimiet per model. Thumbnails, 3MF-info en de 3D-viewer draaien in een apart hulpproces (`renderproc.py`); een enorm model kan daardoor nooit meer de hele server of container laten vollopen. Wordt de limiet overschreden, dan krijgt alleen dat model de melding "Te weinig geheugen om dit model te verwerken". Met `THUMB_WORKERS=3` heb je tot 3 × deze limiet nodig.
- `THUMB_TIMEOUT=600` (seconden per model, 0 = geen limiet) en `THUMB_ISOLATE=0` (hulpproces uitzetten; alles draait dan in de app zelf, alleen voor foutzoeken).
- `THUMB_MAX_TRIS=250000` (standaard): modellen met meer driehoeken worden voor de thumbnail uitgedund. Een thumbnail is 384 px, dus het verschil is niet te zien, maar een model van 1 miljoen driehoeken is zo ruim 4x sneller.
- Laat de pc het zware werk doen: draai Modelarr lokaal op de hele share, kopieer daarna de `config`-map naar de NAS en gebruik onder Mediabeheer "Pad wijzigen". De thumbnails blijven geldig.
