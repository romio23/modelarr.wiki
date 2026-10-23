# Scannen en zoeken

🇬🇧 English: [Scanning and search](Scanning-and-Search) · [Terug naar Home](NL-Home)

## Hoe nieuwe bestanden worden opgenomen

- Live bestandswachter (inotify) op elke root folder op een lokale schijf, met 3 sec debounce. Op netwerkshares (NFS/SMB/CIFS)
  wordt de wachter niet gebruikt: die levert toch geen events voor wijzigingen van andere computers, en het opzetten ervan
  over een grote share duurde minuten voordat de website beschikbaar was.
- Extra scan elke N minuten (standaard 5): zo worden NFS/SMB-shares bijgehouden, want die geven geen events door
  voor wijzigingen die vanaf andere computers komen.
- Nieuwe of gewijzigde bestanden worden pas opgenomen als ze 10 sec oud zijn én hun grootte 10 sec gelijk is gebleven
  (kopieën via SMB/NFS behouden vaak de oude datum). Een eerste import duurt daarom minstens ±10 sec langer.
- Symlinks worden niet gevolgd.
- Verplaatst/hernoemd buiten de app (zelfde grootte + datum) = zelfde model, categorieën blijven.
- Is een root folder leeg of offline, dan wordt er niets uit de bibliotheek verwijderd.
- Mappen die beginnen met `.`, `@` of `#` (o.a. Synology `@eaDir`, `#recycle`) worden overgeslagen.
- Opstarttijd controleren: `journalctl -u modelarr | grep -E "Database gereed|Webserver start|Bestandswachter"` (Docker: `docker logs modelarr`).

## Zoeken en filters

Het zoekveld zoekt in bestandsnaam, weergavenaam, categorie, extensie, map en 3MF-info (ontwerper, titel, printer...).
Meerdere woorden moeten allemaal kloppen. Beperk tot een veld met een prefix: `naam:` `ext:` `cat:` `map:` `ontwerper:`,
bijvoorbeeld `rack ext:3mf cat:server map:lab` of `cat:"10 inch"`.
Daarnaast filters op categorie, formaat en: zonder preview, recent toegevoegd (standaard 7 dagen) en grote bestanden
(standaard vanaf 50 MB); beide drempels staan onder Instellingen → Mediabeheer.
