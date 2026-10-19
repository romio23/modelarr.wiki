# Bambuddy integration

🇳🇱 Nederlands: [Bambuddy-koppeling](NL-Bambuddy) · [Back to Home](Home)

If you use [Bambuddy](https://github.com/maziggy/bambuddy) (self-hosted print management for Bambu Lab printers) you can connect it in two ways. It is optional and stays off while the address or key is empty.
1. In Bambuddy, create a key under **Settings → API Keys** (it is shown only once).
2. In Modelarr, enter the address (for example `http://192.168.1.20:8000`) and the key under **Settings → General → Bambuddy**. Click **Save** and then **Test connection**.
- **Sending a model:** open a `.3mf`, `.gcode` or `.stl` model and click **↗ Send to Bambuddy…**. Choose **Put in library**, or pick a printer and choose **Add to queue**. Nothing is ever started: you start it yourself in Bambuddy. Only administrators see this button. **Bambuddy's queue only accepts sliced files** (`.gcode` or a 3MF with G-code inside, i.e. exported as "sliced" from your slicer). An STL or an unsliced 3MF can be put in the library but not in the queue; Modelarr tells you this beforehand.
- **Print history:** every 30 minutes (or with **Sync now**) Bambuddy's print log is imported into Modelarr's print log. An entry is linked to the model with the same name, only if that is unambiguous (with two models of the same name the `.3mf` is chosen; if more remain it is skipped). Successful and failed prints are imported, with printer, weight, time and the reason if any. Prints that are still running or were cancelled, and entries without a matching model, are not imported; they are tried again next time. An entry is imported only once, even if you delete it in Modelarr later.
- **Filament use and Spoolman:** Bambuddy tracks filament use itself. If you import prints through the sync, do **not** also let Modelarr deduct use from a spool, or it is deducted twice.
- **Key:** the API key is stored in Modelarr's database (like its own API key) and is never sent back to the browser. **Clear key** turns the integration off.
