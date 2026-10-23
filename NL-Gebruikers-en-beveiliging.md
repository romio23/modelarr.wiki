# Gebruikers en beveiliging

🇬🇧 English: [Users and security](Users-and-Security) · [Terug naar Home](NL-Home)

## Gebruikers en toegang

Zonder accounts kan iedereen met toegang tot het adres alles (de app waarschuwt daarvoor). Maak onder Instellingen → Gebruikers eerst je eigen
**beheerdersaccount** aan; vanaf dat moment moet iedereen inloggen. Daarna kun je **gasten** toevoegen, bijvoorbeeld bekenden die je collectie mogen gebruiken:
- **Beheerder:** alles.
- **Gast (kijker):** de bibliotheek bekijken, zoeken en filteren, en (per gast in te stellen) modellen downloaden en openen in de slicer. Een gast kan niets
  wijzigen of beheren, en ziet geen notities, printlogboek, favorieten of de bestandspaden op je schijf. Zonder download-recht ziet een gast alleen de thumbnails.
  Downloads van gasten komen met hun naam in Activiteit → Geschiedenis.
- **Uploaden:** per gast in te stellen (kolom "Uploaden"; beheerders mogen altijd). Wie mag uploaden ziet in de bibliotheek de knop **⬆ Uploaden**: kies de root folder en map (of maak een nieuwe map), vink de categorieën aan en kies een of meer modellen. Een bestand met een bestaande naam wordt nooit overschreven (er komt (2) achter), alleen toegestane bestandstypen en bestanden tot `MAX_FILE_MB` worden aangenomen, en er wordt nooit buiten de root folder geschreven. De root folder moet beschrijfbaar zijn (niet `:ro` gekoppeld). Het model verschijnt na de eerstvolgende scan (enkele seconden) met de gekozen categorieën; uploads staan in Activiteit → Geschiedenis. Een gast met upload-recht kan verder niets wijzigen en ziet geen paden op je schijf.
- **E-mailadres (optioneel):** bij een account kun je een e-mailadres opslaan; inloggen kan dan ook met dat adres. De app verstuurt zelf geen e-mail (er is geen mailserver ingesteld).
- **Beveiliging:** wachtwoorden zijn versleuteld opgeslagen (minstens 8 tekens), na 5 foute pogingen is inloggen 10 minuten geblokkeerd (per adres), de sessiecookie
  is niet door scripts te lezen en verzoeken vanaf andere websites worden geweigerd. Wijzig je een wachtwoord of zet je een account uit, dan vervalt de lopende sessie direct.
  Je kunt de laatste beheerder niet verwijderen of degraderen; "Alle accounts verwijderen" zet het inloggen weer uit.
- **Op internet delen:** doe dat alleen via HTTPS (bijvoorbeeld de reverse proxy van je NAS), want zonder HTTPS reizen wachtwoorden onversleuteld.
  Achter een reverse proxy zien alle gebruikers hetzelfde adres, dus de blokkade na foute pogingen geldt dan voor iedereen samen.
- **Bestaande inlog:** een eerder ingestelde enkele inlog wordt bij de update automatisch een beheerdersaccount. `AUTH_USER`/`AUTH_PASS` maken bij de eerste start
  een beheerder aan als er nog geen accounts zijn. De API-sleutel (header `X-Api-Key`) geeft beheerdersrechten voor koppelingen; ondertekende downloadlinks blijven 10 minuten werken zonder inloggen.

## Veilig standaard

De app indexeert standaard alleen: bestanden hernoemen of naar de prullenbak verplaatsen moet je per root folder aanzetten
(Instellingen → Mediabeheer, of `ALLOW_ORGANIZE=1`). De weergavenaam, notities enzovoort in de database kun je altijd wijzigen.
Zet je volume bovendien op `:ro`, dan kan de app helemaal niets aan je bestanden doen.
Staat de config-map (met de SQLite-database) op een netwerkshare (NFS/SMB), dan waarschuwt de app: SQLite is daar onbetrouwbaar.
