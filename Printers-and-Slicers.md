# Printers, plates and slicers

🇳🇱 Nederlands: [Printers, platen en slicers](NL-Printers-en-slicers) · [Back to Home](Home)

## Printers and "does this fit my printer?"

Under Settings → Printers you enter your printers with the bed size (X, Y, Z in mm); there are presets for Bambu Lab
(A1 mini, A1, P1P, P1S, X1 Carbon, P2S, H2S; always check the sizes against your own printer, the H2D is missing because sources differ).
Every model then shows "Fits on: ✓ P1S · ✗ A1 mini" and in the library there is a "Fits on …" filter. A model may be rotated 90°;
the check uses the dimensions of the whole model, so for a 3MF with several parts, those of the whole layout.

## Multiple plates (Bambu Studio / OrcaSlicer)

If a 3MF has multiple plates, the viewer shows tabs "All / Plate 1 / Plate 2 …" and you can keep the print log per plate.
PrusaSlicer files have no plates.

## Zip files

Models in zip files are searched and previewed without unpacking (only that one part is temporarily extracted). They appear in the
library with the label ZIP, with thumbnail, dimensions, categories, notes and take part in the duplicate check (also against loose copies).
A zip that you move or rename keeps its models; if the zip changes, existing parts keep their categories.
Limitations: only `.zip` (no rar/7z), parts larger than `MAX_FILE_MB` are skipped, and a part from a zip cannot be
renamed or moved to the trash (you can change the display name). You can turn it off under Media management; those models then disappear from the library.

## Opening in your slicer

- **Open in Bambu Studio** (or OrcaSlicer / PrusaSlicer, selectable under General): the app makes a temporary, signed download link (10 minutes, with no
  password in the link) and passes it to the slicer, which fetches the file itself. The address of the app must therefore be reachable from your computer.
  Whether Bambu Studio accepts such an address on your local network cannot be tested without the slicer; if it does not work, use Download or the next option.
- **Open with default application**: only appears if your browser runs on the same computer as the app (e.g. the Windows version); the file then
  opens with the program Windows/macOS chooses for it.
