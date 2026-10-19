# Ontwikkeling en tests

🇬🇧 English: [Development and tests](Development) · [Terug naar Home](NL-Home)

Alles in één keer: `python tests/run_all.py` (vereist node en de pakketten uit requirements.txt; duurt enkele minuten). Losse onderdelen:
- `python tests/<naam>.py` voor de Python-tests (database, scanner, accounts, verhuizen van paden, printlogboek, zip en platen, back-up).
- `node tests/ui_test.mjs` voert de echte `static/app.js` uit met een nagebouwde pagina en server en draait de controles in `tests/ui/` (optioneel: `node tests/ui_test.mjs <deel van de bestandsnaam>`).
- `node tests/i18n_test.mjs` en `python tests/test_i18n_server.py` voor de Engelse versie.
