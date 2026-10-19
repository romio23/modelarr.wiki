# Updating

🇳🇱 Nederlands: [Bijwerken](NL-Bijwerken) · [Back to Home](Home)

Put the new zip next to your `docker-compose.yml` (or in your Downloads folder) and run in that folder:

```
sh update.sh                      # finds the newest modelarr*.zip itself
sh update.sh path/to/new.zip      # or give the zip
```

The script replaces the program files, leaves `config/` (database, thumbnails, settings) and your own `docker-compose.yml` alone and rebuilds the container. In an LXC you run it from `/opt/modelarr` (`cd /opt/modelarr && sh update.sh --upgrade /root/modelarr.zip`). On a Synology: SSH or a scheduled task ("User-defined script", as root). Without SSH: unpack the zip via File Station, overwrite everything except `config` and `docker-compose.yml`, and in Container Manager choose Project → Rebuild (the exact name differs per DSM version).

### Large libraries

Searching, filtering, sorting and paging happen on the server: the browser only gets the page you see (for example 100 models) and not the whole list. That keeps memory low and the display fast, even with tens of thousands of models. The list on the server is remembered until something changes.

### Updating the components (Docker and LXC)

`sh update.sh --upgrade` also updates the components besides the program files. The script recognizes by itself where it runs:

- **Docker** (folder with `docker-compose.yml`): rebuilds with `--pull --no-cache`, so with the newest Python base image and the newest packages. Without `--upgrade`, Docker reuses the old layers.
- **LXC** (`/opt/modelarr`, with `venv`): updates the Python packages (`pip install -U`) and restarts the service. Run the script from `/opt/modelarr` there. You update the operating system with `apt-get update && apt-get -y upgrade`. Running `sh install-lxc.sh` again is also fine and safe.

The messages "Running pip as the 'root' user" and "A new release of pip is available" during the build are only notices, not errors. In this version they are turned off.
