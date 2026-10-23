# API en koppelingen

🇬🇧 English: [API and integrations](API) · [Terug naar Home](NL-Home)

De API-sleutel staat onder **Instellingen → Algemeen** (daar maak je ook een nieuwe; de oude werkt dan niet meer). Stuur hem mee als header `X-Api-Key`. Daarmee kom je zonder inloggen bij de API, met **beheerdersrechten**. Behandel hem dus als een wachtwoord:

- Zet hem nooit in een link (`?apikey=` wordt bewust geweigerd) en deel hem niet.
- Voor verzoeken met de sleutel hoef je geen `X-Requested-With`-header mee te sturen.
- Gebruik hem alleen via je eigen netwerk of via https.

Alle antwoorden zijn JSON. Foutmeldingen hebben de vorm `{"error": "…"}`. In de voorbeelden is `nas:8765` het adres van Modelarr en `SLEUTEL` je API-sleutel.

**Lezen**

| Opdracht | Wat het doet |
|---|---|
| `GET /api/rev` | Korte status: aantal thumbnails in de wachtrij (`pending`), mislukt (`failed`), groepen duplicaten (`dups`) en de voortgang van een lopende scan (`scan`). Handig voor Home Assistant. |
| `GET /api/status` | Aantallen, root folders en gezondheidsmeldingen. |
| `GET /api/library?page=0&size=50` | Modellen, per pagina. Zonder `page` krijg je de hele lijst (bij tienduizenden modellen een groot antwoord). |
| `GET /api/history` | De laatste 300 gebeurtenissen (het logboek). |
| `GET /api/wanted` | Modellen waarvan de thumbnail is mislukt, met de reden. |
| `GET /api/duplicates` | Groepen dubbele bestanden. |
| `GET /api/file/<id>` | Het modelbestand zelf downloaden. |
| `GET /api/thumb/<id>.png` | De thumbnail. |

Bij `/api/library` kun je dezelfde zoek- en filterregels gebruiken als in de app: `q` (zoektekst met prefixen als `ext:3mf cat:server map:lab`), `cat` (categorie-id, `none` of `all`), `ext`, `flt` (`all`, `nopreview`, `recent`, `big`, `dup`, `fav`, `toprint`, `printed`, `failedprint` of `fit:<printer-id>`), `sort` (`name`, `added`, `size`), `page` (begint bij 0) en `size` (aantal per pagina, `0` = alles). Het antwoord bevat `models` (de pagina), `total` (aantal dat past), `all` (aantal in de bibliotheek), `pages` en `ids` (alle id's die passen).

**Wijzigen** (POST, met `Content-Type: application/json`)

| Opdracht | Body |
|---|---|
| `POST /api/models/<id>` | Een of meer van: `display` (weergavenaam), `notes`, `favorite` (true/false), `printed` (`""`, `"toprint"`, `"printed"`), `source_url`, `filename` (alleen als hernoemen aan staat voor die root). |
| `POST /api/models/bulk` | `{"model_ids": [1,2,3], "favorite": true}` en/of `"printed": "toprint"`. |
| `POST /api/categories` | `{"name": "Rack"}`, geeft het `id` terug. |
| `POST /api/assign` | `{"model_ids": [1,2,3], "category_id": 4, "action": "add"}` (of `"remove"`). |
| `POST /api/models/trash` | `{"ids": [5,6]}`: verplaatst dubbele bestanden naar `.prullenbak` (nooit de laatste kopie). |
| `POST /api/tasks/scan/run` | Scan starten. Andere taken: `rebuild` (alle thumbnails opnieuw), `backup`, `thumbcheck`. |
| `POST /api/wanted/retry` | `{}` probeert alle mislukte thumbnails opnieuw, of `{"ids": [..]}`. |

**Voorbeelden**

```
# eerste 50 favoriete modellen met "rack" in de naam
curl -H "X-Api-Key: SLEUTEL" "http://nas:8765/api/library?page=0&size=50&q=rack&flt=fav"

# model 12 als favoriet markeren en een notitie toevoegen
curl -X POST -H "X-Api-Key: SLEUTEL" -H "Content-Type: application/json" \
     -d '{"favorite": true, "notes": "Printen in PETG"}' http://nas:8765/api/models/12

# categorie 3 aan een aantal modellen toevoegen
curl -X POST -H "X-Api-Key: SLEUTEL" -H "Content-Type: application/json" \
     -d '{"model_ids": [12, 13, 14], "category_id": 3, "action": "add"}' http://nas:8765/api/assign

# scan starten en de voortgang volgen
curl -X POST -H "X-Api-Key: SLEUTEL" http://nas:8765/api/tasks/scan/run
curl -H "X-Api-Key: SLEUTEL" http://nas:8765/api/rev
```

Python:

```python
import requests
api = "http://nas:8765"; h = {"X-Api-Key": "SLEUTEL"}
st = requests.get(f"{api}/api/rev", headers=h).json()
print(st["pending"], "thumbnails in de wachtrij")
```

Home Assistant (`configuration.yaml`):

```yaml
sensor:
  - platform: rest
    name: Modelarr thumbnails te doen
    resource: http://nas:8765/api/rev
    headers: {X-Api-Key: SLEUTEL}
    value_template: "{{ value_json.pending }}"
    scan_interval: 60
```

Wat hier niet staat (roots, printers, gebruikers, instellingen) kan ook, maar is bedoeld voor de app zelf en kan van versie tot versie veranderen. Wil je dat gebruiken, kijk dan in `app.py` bij de regels `@app.get` en `@app.post`.
