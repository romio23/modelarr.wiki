# Scanning and search

🇳🇱 Nederlands: [Scannen en zoeken](NL-Scannen-en-zoeken) · [Back to Home](Home)

## How new files are picked up

- Live file watcher (inotify) on every root folder on a local disk, with a 3 second debounce. On network shares (NFS/SMB/CIFS)
  the watcher is not used: it gets no events for changes from other computers anyway, and setting it up over a large share
  took minutes before the website became available.
- An extra scan every N minutes (default 5): this is how NFS/SMB shares are kept up to date, because they do not pass on events
  for changes made from other computers.
- New or changed files are only picked up once they are 10 seconds old *and* their size has stayed the same for 10 seconds
  (copies over SMB/NFS often keep the old date). A first import therefore takes at least about 10 seconds longer.
- Symlinks are not followed.
- Moved/renamed outside the app (same size + date) = same model, categories are kept.
- If a root folder is empty or offline, nothing is removed from the library.
- Folders that start with `.`, `@` or `#` (e.g. Synology `@eaDir`, `#recycle`) are skipped.
- Check startup time: `journalctl -u modelarr | grep -E "Database gereed|Webserver start|Bestandswachter"` (Docker: `docker logs modelarr`).

## Search and filters

The search field searches file name, display name, category, extension, folder and 3MF info (designer, title, printer...).
Multiple words must all match. Limit to one field with a prefix: `naam:` (name) `ext:` `cat:` `map:` (folder) `ontwerper:` (designer),
for example `rack ext:3mf cat:server map:lab` or `cat:"10 inch"`.
There are also filters on category, format and: no preview, recently added (default 7 days) and large files
(default from 50 MB); both thresholds are under Settings → Media management.
