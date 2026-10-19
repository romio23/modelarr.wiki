# Development and tests

🇳🇱 Nederlands: [Ontwikkeling en tests](NL-Ontwikkeling-en-tests) · [Back to Home](Home)

All in one go: `python tests/run_all.py` (requires node and the packages from requirements.txt; takes a few minutes). Separate parts:
- `python tests/<name>.py` for the Python tests (database, scanner, accounts, moving paths, print log, zip and plates, backup).
- `node tests/ui_test.mjs` runs the real `static/app.js` with a simulated page and server and runs the checks in `tests/ui/` (optional: `node tests/ui_test.mjs <part of the file name>`).
- `node tests/i18n_test.mjs` and `python tests/test_i18n_server.py` for the English version.
