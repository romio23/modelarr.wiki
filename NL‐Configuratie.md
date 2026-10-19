# Configuratie

🇬🇧 English: [Configuration](Configuration) · [Terug naar Home](NL-Home)

| Variabele | Standaard | Betekenis |
|---|---|---|
| `MODELS_DIR` | – | Standaard root folder(s), komma-gescheiden |
| `CONFIG_DIR` | `/config` (Docker) | Database, thumbnails en instellingen |
| `PORT` / `HOST` | `8765` / `0.0.0.0` | Poort en bind-adres |
| `AUTH_USER` / `AUTH_PASS` | – | Maakt bij de eerste start een beheerdersaccount aan (als er nog geen accounts zijn) |
| `MAX_FILE_MB` | `400` | Grotere bestanden krijgen geen thumbnail |
| `YIELD_TO_USERS` | `1` | `0` = de achtergrondtaak wacht nooit even als je de app gebruikt |
| `BACKUP_DIR` | `<config>/backups` | Map voor de dagelijkse back-ups (zie [Back-ups](NL-Back-ups)); de instelling in de app gaat voor |
| `ALLOW_ORGANIZE` | – | `1` = hernoemen/verplaatsen toestaan voor de roots uit `MODELS_DIR` (standaard alleen indexeren) |

Overige instellingen (scaninterval, extensies, thumbnailgrootte, extra root folders, authenticatie,
API-sleutel) staan in de app onder **Instellingen**.
