# Language

🇳🇱 Nederlands: [Taal](NL-Taal) · [Back to Home](Home)

At the bottom left of the navigation (and on the login page) are the NL and EN buttons. The choice is remembered per browser; without a choice the app follows the language of the browser.
- Dutch is the source language. The English text is in `static/i18n-en.js` (Dutch text, English text) and is applied in the browser on the page, also to messages from the server. Names of models, categories and notes are never translated.
- The Logs page stays Dutch. A text that is not in the word list stays Dutch.
- **Adding a text:** put it in `static/i18n-en.js` under `exact` (whole text), `phrases` (phrase next to a filled-in value) or `patterns` (regular expression for a different word order). `node tests/i18n_test.mjs` and `python tests/test_i18n_server.py` report which visible text does not have a translation yet.
