# API and integrations

🇳🇱 Nederlands: [API en koppelingen](NL-API) · [Back to Home](Home)

The API key is under **Settings → General** (that is also where you create a new one; the old one then stops working). Send it as the header `X-Api-Key`. With it you reach the API without logging in, with **administrator rights**. So treat it like a password:

- Never put it in a link (`?apikey=` is deliberately refused) and do not share it.
- For requests with the key you do not need to send an `X-Requested-With` header.
- Only use it on your own network or via https.

All responses are JSON. Error messages have the form `{"error": "…"}`. In the examples `nas:8765` is the address of Modelarr and `KEY` is your API key.

**Reading**

| Command | What it does |
|---|---|
| `GET /api/rev` | Short status: number of thumbnails in the queue (`pending`), failed (`failed`), groups of duplicates (`dups`) and the progress of a running scan (`scan`). Handy for Home Assistant. |
| `GET /api/status` | Counts, root folders and health messages. |
| `GET /api/library?page=0&size=50` | Models, per page. Without `page` you get the whole list (a large response with tens of thousands of models). |
| `GET /api/history` | The last 300 events (the log). |
| `GET /api/wanted` | Models whose thumbnail failed, with the reason. |
| `GET /api/duplicates` | Groups of duplicate files. |
| `GET /api/file/<id>` | Download the model file itself. |
| `GET /api/thumb/<id>.png` | The thumbnail. |

With `/api/library` you can use the same search and filter rules as in the app: `q` (search text with prefixes such as `ext:3mf cat:server map:lab`), `cat` (category id, `none` or `all`), `ext`, `flt` (`all`, `nopreview`, `recent`, `big`, `dup`, `fav`, `toprint`, `printed`, `failedprint` or `fit:<printer-id>`), `sort` (`name`, `added`, `size`), `page` (starts at 0) and `size` (number per page, `0` = all). The response contains `models` (the page), `total` (the number that match), `all` (the number in the library), `pages` and `ids` (all ids that match).

**Changing** (POST, with `Content-Type: application/json`)

| Command | Body |
|---|---|
| `POST /api/models/<id>` | One or more of: `display` (display name), `notes`, `favorite` (true/false), `printed` (`""`, `"toprint"`, `"printed"`), `source_url`, `filename` (only if renaming is on for that root). |
| `POST /api/models/bulk` | `{"model_ids": [1,2,3], "favorite": true}` and/or `"printed": "toprint"`. |
| `POST /api/categories` | `{"name": "Rack"}`, returns the `id`. |
| `POST /api/assign` | `{"model_ids": [1,2,3], "category_id": 4, "action": "add"}` (or `"remove"`). |
| `POST /api/models/trash` | `{"ids": [5,6]}`: moves duplicate files to `.prullenbak` (never the last copy). |
| `POST /api/tasks/scan/run` | Start a scan. Other tasks: `rebuild` (all thumbnails again), `backup`, `thumbcheck`. |
| `POST /api/wanted/retry` | `{}` retries all failed thumbnails, or `{"ids": [..]}`. |

**Examples**

```
# first 50 favorite models with "rack" in the name
curl -H "X-Api-Key: KEY" "http://nas:8765/api/library?page=0&size=50&q=rack&flt=fav"

# mark model 12 as a favorite and add a note
curl -X POST -H "X-Api-Key: KEY" -H "Content-Type: application/json" \
     -d '{"favorite": true, "notes": "Print in PETG"}' http://nas:8765/api/models/12

# add category 3 to a number of models
curl -X POST -H "X-Api-Key: KEY" -H "Content-Type: application/json" \
     -d '{"model_ids": [12, 13, 14], "category_id": 3, "action": "add"}' http://nas:8765/api/assign

# start a scan and follow the progress
curl -X POST -H "X-Api-Key: KEY" http://nas:8765/api/tasks/scan/run
curl -H "X-Api-Key: KEY" http://nas:8765/api/rev
```

Python:

```python
import requests
api = "http://nas:8765"; h = {"X-Api-Key": "KEY"}
st = requests.get(f"{api}/api/rev", headers=h).json()
print(st["pending"], "thumbnails in the queue")
```

Home Assistant (`configuration.yaml`):

```yaml
sensor:
  - platform: rest
    name: Modelarr thumbnails to do
    resource: http://nas:8765/api/rev
    headers: {X-Api-Key: KEY}
    value_template: "{{ value_json.pending }}"
    scan_interval: 60
```

What is not listed here (roots, printers, users, settings) is possible too, but is meant for the app itself and may change from version to version. If you want to use it, look in `app.py` at the `@app.get` and `@app.post` lines.

