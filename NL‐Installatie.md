# Installatie

🇬🇧 English: [Installation](Installation) · [Terug naar Home](NL-Home)

Stap-voor-stap handleidingen (voor Windows zie [Installatie: Windows](NL-Installatie-Windows)):

1. **Docker op een Synology** (Container Manager)
2. **Docker op een gewone Linux-server of pc**
3. **Proxmox LXC** (zonder Docker)

Wat voor alle drie geldt:

- Modelarr gebruikt poort **8765**, niet 5000 (die gebruikt Synology DSM).
- Paden in de app zijn altijd paden **zoals de app ze ziet**: `/models` in Docker, `/mnt/3d-modellen` in de LXC. Nooit het pad op je NAS.
- Houd de database (`config`) **lokaal** bij de app, niet op een netwerkshare. Je back-ups zet je juist wél het liefst op een andere plek (zie [Back-ups](NL-Back-ups)).
- Draai maar één exemplaar tegelijk op dezelfde database.

## Handleidingen

- [Installatie: Windows](NL-Installatie-Windows)
- [Installatie: Docker op een Synology](NL-Installatie-Synology)
- [Installatie: Docker op Linux of pc](NL-Installatie-Docker)
- [Installatie: Proxmox LXC](NL-Installatie-Proxmox-LXC)
