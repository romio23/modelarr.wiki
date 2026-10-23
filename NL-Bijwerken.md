# Bijwerken

🇬🇧 English: [Updating](Updating) · [Terug naar Home](NL-Home)

Zet de nieuwe zip naast je `docker-compose.yml` (of in je Downloads-map) en draai in die map:

```
sh update.sh                      # zoekt zelf de nieuwste modelarr*.zip
sh update.sh pad/naar/nieuw.zip   # of geef de zip op
```

Het script vervangt de programmabestanden, laat `config/` (database, thumbnails, instellingen) en je eigen `docker-compose.yml` ongemoeid en bouwt de container opnieuw. In een LXC draai je het vanuit `/opt/modelarr` (`cd /opt/modelarr && sh update.sh --upgrade /root/modelarr.zip`). Op een Synology: SSH of een geplande taak ("Door gebruiker gedefinieerd script", als root). Zonder SSH: pak de zip uit via File Station, overschrijf alles behalve `config` en `docker-compose.yml`, en kies in Container Manager → Project → Opnieuw opbouwen.

### Grote bibliotheken

Zoeken, filteren, sorteren en pagineren gebeurt op de server: de browser krijgt alleen de pagina die je ziet (bijvoorbeeld 100 modellen) en niet de hele lijst. Dat houdt het geheugen laag en de weergave snel, ook bij tienduizenden modellen. De lijst op de server wordt onthouden tot er iets verandert.

### Onderdelen bijwerken (Docker en LXC)

`sh update.sh --upgrade` werkt naast de programmabestanden ook de onderdelen bij. Het script herkent zelf waar het draait:

- **Docker** (map met `docker-compose.yml`): bouwt opnieuw met `--pull --no-cache`, dus met de nieuwste Python-basisimage en de nieuwste pakketten. Zonder `--upgrade` hergebruikt Docker de oude lagen.
- **LXC** (`/opt/modelarr`, met `venv`): werkt de Python-pakketten bij (`pip install -U`) en herstart de service. Draai het script daar vanuit `/opt/modelarr`. Het besturingssysteem werk je bij met `apt-get update && apt-get -y upgrade`. `sh install-lxc.sh` opnieuw draaien kan ook en is veilig.

De meldingen "Running pip as the 'root' user" en "A new release of pip is available" tijdens het bouwen zijn alleen mededelingen, geen fouten. In deze versie zijn ze uitgezet.
