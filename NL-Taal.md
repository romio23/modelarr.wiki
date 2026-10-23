# Taal

🇬🇧 English: [Language](Language) · [Terug naar Home](NL-Home)

Linksonder in de navigatie (en op de inlogpagina) staan de knoppen NL en EN. De keuze wordt per browser onthouden; zonder keuze volgt de app de taal van de browser.
- Nederlands is de brontaal. De Engelse tekst staat in `static/i18n-en.js` (Nederlandse tekst, Engelse tekst) en wordt in de browser op de pagina toegepast, ook op meldingen van de server. Namen van modellen, categorieën en notities worden nooit vertaald.
- De pagina Logs blijft Nederlands. Een tekst die niet in de woordenlijst staat, blijft Nederlands.
- **Een tekst toevoegen:** zet hem in `static/i18n-en.js` onder `exact` (hele tekst), `phrases` (zinsdeel naast een ingevulde waarde) of `patterns` (reguliere expressie voor een andere woordvolgorde). `node tests/i18n_test.mjs` en `python tests/test_i18n_server.py` melden welke zichtbare tekst nog geen vertaling heeft.
