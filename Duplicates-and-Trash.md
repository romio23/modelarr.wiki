# Duplicates and trash

🇳🇱 Nederlands: [Duplicaten en prullenbak](NL-Duplicaten-en-prullenbak) · [Back to Home](Home)

Under **Duplicates** you find files that are in your library more than once:
- **Identical:** exactly the same content (hash), also under a different name or in a different folder. Only files of the same size
  are compared, so little is read. When a new duplicate file appears, there is a message in Activity → History.
- **Possibly the same mesh:** same number of triangles and dimensions (e.g. STL and 3MF of the same model). That is a hint, not proof.
With "Move to trash" you move a file to `<root folder>/.prullenbak` (the trash folder); nothing is deleted for good and the last copy
of a group can never be moved. In the library there is a "Duplicate files" filter and a ⧉ label on the cards.

### Models from the library to the trash

Select models in the library (checkboxes, Shift+click for a range, or "Select all") and choose **🗑 Move to trash**. You first get a confirmation with the number. The files go to `<root folder>/.prullenbak` and are not deleted for good. To get them back, move them out of that folder and start a scan. This only works for roots where "move" is turned on (Settings → Media management); models inside a zip are skipped. What fails stays selected, with the reason in the message. The log (Activity → History) records every moved file. The buttons "Add to category" and "Remove from category" next to it do not touch the files themselves.

**Right-click menu:** right-click a model (card or table row) for the same actions: add to category, remove from category, favorite, not favorite and move to trash. If the model is in your selection, the menu applies to the whole selection, otherwise only to that model. After every action the selection is cleared. Only what failed when moving to the trash stays selected. Guests get the normal browser menu. On a phone or tablet you get the same menu by pressing and holding a model for about half a second; tap "Add to category" or "Remove from category" to see the categories.
