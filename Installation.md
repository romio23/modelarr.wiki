# Installation

🇳🇱 Nederlands: [Installatie](NL-Installatie) · [Back to Home](Home)

Step-by-step guides (for Windows see [Installation: Windows](Installation-Windows)):

1. **Docker on a Synology** (Container Manager)
2. **Docker on a regular Linux server or PC**
3. **Proxmox LXC** (without Docker)

What applies to all three:

- Modelarr uses port **8765**, not 5000 (Synology DSM uses that one).
- Paths in the app are always paths **as the app sees them**: `/models` in Docker, `/mnt/3d-modellen` in the LXC. Never the path on your NAS.
- Keep the database (`config`) **local** to the app, not on a network share. Your backups, on the other hand, are best kept somewhere else (see [Backups](Backups)).
- Run only one instance at a time on the same database.

## Guides

- [Installation: Windows](Installation-Windows)
- [Installation: Docker on a Synology](Installation-Synology)
- [Installation: Docker on Linux or PC](Installation-Docker)
- [Installation: Proxmox LXC](Installation-Proxmox-LXC)
