# Installatie: Proxmox LXC

🇬🇧 English: [Installation: Proxmox LXC](Installation-Proxmox-LXC) · [Terug naar Home](NL-Home)

Een LXC is een lichte container met een eigen Debian of Ubuntu. Deze handleiding is geschreven voor het sjabloon `debian-13-standard_13.6-1_amd64.tar.zst`; met Ubuntu zijn de stappen hetzelfde. Alle commando's draai je als `root` in de console van de container.

**1. Container maken** (Proxmox → rechtsboven **Create CT**)

| Tabblad | Instelling |
|---|---|
| General | Hostname `modelarr`, een root-wachtwoord. Zet **"Unprivileged container" uit**; dan kun je later de NAS-share mounten. |
| Template | `debian-13-standard_13.6-1_amd64.tar.zst` (of een Ubuntu-sjabloon) |
| Disks | 10 GB of meer. Database en thumbnails komen hier ook op (tienduizenden thumbnails nemen een paar GB). |
| CPU | 2 cores |
| Memory | **4096 MB**, swap 512 MB. Met 2048 MB zit het geheugen tijdens de eerste scan van tienduizenden modellen vol en gaat de container swappen (traag, veel schijfactiviteit). |
| Network | Bridge `vmbr0`, IPv4 via DHCP (geef hem in je router een vast adres) of een vast IP |
| Confirm | Vink "Start after created" aan |

Heb je de container al met minder geheugen gemaakt? Verhoog het achteraf: container → **Resources → Memory → Edit**. Dat werkt direct, je hoeft niets opnieuw te installeren.

**2. SMB/CIFS toestaan.** Ga naar de container → **Options → Features → Edit**, vink **SMB/CIFS** aan en herstart de container.

**3. Bijwerken en gereedschap installeren** (Console van de container, inloggen als `root`):

```
apt-get update && apt-get -y upgrade
apt-get install -y unzip cifs-utils
```

**4. De NAS-share koppelen.** Maak eerst een inlogbestand. Gebruik een editor zoals hieronder en niet `printf`: een wachtwoord met `%` of `\` gaat er anders fout in. Let op de gebruikersnaam: een typefout geeft "Permission denied".

```
mkdir -p /mnt/3d-modellen
cat > /root/.smbcred <<'EOT'
username=JOUWGEBRUIKER
password=JOUWWACHTWOORD
EOT
chmod 600 /root/.smbcred
echo '//192.168.1.10/3d /mnt/3d-modellen cifs credentials=/root/.smbcred,ro,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
systemctl daemon-reload
mount -a
ls /mnt/3d-modellen
```

De laatste opdracht moet je mappen laten zien. `ro` betekent alleen lezen. Wil je dat Modelarr bestanden mag hernoemen of naar de prullenbak verplaatsen, gebruik dan `rw` en geef het account schrijfrechten op de Synology.

Staat er al een regel voor deze share in `/etc/fstab` en wil je een optie wijzigen? Verwijder de oude regel (`nano /etc/fstab`), draai `umount /mnt/3d-modellen` en daarna `mount -a`. `mount -o remount` werkt niet voor CIFS-opties.

**5. Het zipbestand in de container krijgen.** Het makkelijkst gaat het via de share: zet `modelarr.zip` vanaf je pc in een nieuwe map `_install` op de share, en pak hem uit:

```
mkdir -p /root/inst && cd /root/inst
unzip /mnt/3d-modellen/_install/modelarr.zip
cd modelarr
```

Verwijder de map `_install` daarna weer van de share. Liever zonder share? Zet SSH aan in de container (`apt-get install -y openssh-server`, zet `PermitRootLogin yes` in `/etc/ssh/sshd_config` en draai `systemctl restart ssh`) en kopieer vanaf je pc met `scp modelarr.zip root@<ip>:/root/`. Zet root-inloggen met wachtwoord daarna weer uit.

**6. Installeren:**

```
sh install-lxc.sh
```

Het script installeert Python en de onderdelen, zet het programma in `/opt/modelarr`, bewaart je gegevens in `/var/lib/modelarr` en maakt een service die bij het opstarten mee start. Het duurt een paar minuten. De map `/mnt/3d-modellen` uit stap 4 is de standaard `MODELS_DIR`. Controleer met:

```
systemctl status modelarr
hostname -I
```

**7. Openen.** Ga naar `http://<ip-van-de-container>:8765`. De eerste scan start vanzelf. Volg de voortgang in de app, of in de console met `journalctl -u modelarr -f`.

**8. Een back-upmap instellen.** Kies een plek op een andere machine dan de container, bijvoorbeeld een tweede share op de NAS. Maak op de NAS een gedeelde map `Backups` (met schrijfrechten voor hetzelfde account) en koppel hem in de container:

```
mkdir -p /mnt/back-ups
echo '//192.168.1.10/Backups /mnt/back-ups cifs credentials=/root/.smbcred,rw,vers=3.0,iocharset=utf8,nofail,_netdev 0 0' >> /etc/fstab
systemctl daemon-reload
mount -a
mkdir -p /mnt/back-ups/modelarr
```

Zet daarna de map in `/etc/modelarr.env` (open met `nano /etc/modelarr.env`):

```
BACKUP_DIR=/mnt/back-ups/modelarr
```

Draai `systemctl restart modelarr`. Je kunt de map ook in de app instellen (Instellingen → Mediabeheer → **Back-upmap**); die instelling gaat voor. Klik op **Nu back-uppen** en kijk of er een `library-….db` in `Backups/modelarr` op de NAS staat.

Maak de map `/mnt/back-ups/modelarr` bewust zelf aan, **terwijl de share gekoppeld is**. Modelarr maakt een ontbrekende back-upmap namelijk niet zelf aan. Is de share bij het opstarten niet gekoppeld (NAS nog uit), dan bestaat de map niet, mislukt de back-up met een duidelijke melding en volgt na een uur een nieuwe poging. Zo komen je back-ups nooit stilletjes op de eigen schijf van de container terecht.

**9. Laten meestarten.** Zet in Proxmox bij de container **Options → Start at boot** op **Yes**. Maak ook een Proxmox-back-up van de container (Datacenter → Backup) als je de hele installatie wilt kunnen terugzetten.

**Bijwerken:** zet de nieuwe zip in de container (bijvoorbeeld in `/root`) en draai:

```
cd /opt/modelarr
sh update.sh --upgrade /root/modelarr.zip
```

Database en thumbnails blijven bewaard. Je bestaande `/etc/modelarr.env` wordt niet overschreven: voeg `BACKUP_DIR` daar zelf toe.

**Meldingen bij het koppelen van de share**

| Melding | Oorzaak en oplossing |
|---|---|
| `mount error(13): Permission denied` | De NAS weigert de inlog. Controleer met `cat -A /root/.smbcred` of er geen typefout, spatie of vreemd teken in staat. Typ als test het wachtwoord handmatig: `mount -t cifs //192.168.1.10/3d /mnt/3d-modellen -o username=GEBRUIKER,vers=3.0`. Werkt dat, dan zit de fout in het inlogbestand. Anders: controleer of het account op de Synology SMB mag gebruiken en rechten op de share heeft, en probeer `vers=3.1.1` of `vers=2.1`. |
| `mount error(22): Invalid argument` | Meestal een dubbele of onjuiste regel in `/etc/fstab`, of `mount -o remount` op een CIFS-koppeling. Verwijder de oude regel, `umount` en `mount -a`. |
| `Operation not permitted` | De feature SMB/CIFS staat niet aan (stap 2), of de container is unprivileged. |
| `mount: ... could not resolve address` | Controleer het IP-adres of de naam van de NAS en of de container netwerk heeft (`ping 192.168.1.10`). |
| De share is leeg na een herstart | De NAS stond nog niet aan toen de container opstartte. Draai `mount -a` en `systemctl restart modelarr`. |
