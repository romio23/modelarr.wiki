# Thumbnails and file types

🇳🇱 Nederlands: [Thumbnails en bestandstypen](NL-Thumbnails-en-bestandstypen) · [Back to Home](Home)

## Thumbnails

- **3MF, FCStd and G-code:** the embedded image of the file is used if there is one (e.g. the plate image from Bambu Studio);
  otherwise the app renders it itself. In Settings you can always make it render itself.
- **Own capture:** rotate a model in the detail window and choose "View as thumbnail". That stays until you choose "Regenerate thumbnail"
  or the file changes.
- **Gentle on a NAS:** the background task runs at low priority, pauses when you use the app, can insert a pause between
  thumbnails and can be paused under Activity → Queue.

## More file types

Besides the model formats with preview, CAD and project files are indexed by default too (STEP, F3D, Blender, SketchUp, SolidWorks,
FBX, DXF...). They appear in the library without a 3D preview, are searchable and take part in the duplicate check.
Zip, rar and 7z are not on by default: add them under Settings → Media management → File extensions if you want to catalog packages as a whole.

## 3MF information

From 3MF files the title, designer, application, license and creation date are read, plus (when present) printer, layer height,
nozzle, filament type and, for Bambu Studio, print time and filament use. Visible in the detail window and searchable.

## Formats

Thumbnails and 3D view: STL, 3MF (including slicer files and multiple plates), OBJ, PLY, GLB/GLTF.
OBJ/GLB/GLTF are read as Y-up, STL/3MF/PLY as Z-up.

## Faster thumbnails (NAS)

Thumbnails are made in the background. On a slow NAS that can take hours to days with tens of thousands of files. Three levers:

- `THUMB_WORKERS=3` (environment variable, default 1): several thumbnails at once. On a DS423 (4 cores, 2 GB RAM) 3 is safe; higher has little point and costs memory.
- `THUMB_MEM_MB=4096` (default 4096, 0 = no limit): memory limit per model. Thumbnails, 3MF info and the 3D viewer run in a separate helper process (`renderproc.py`), so one huge model can no longer fill up the whole server or container. If the limit is exceeded, only that model gets the message "Te weinig geheugen om dit model te verwerken" (not enough memory). With `THUMB_WORKERS=3` you need up to 3 × this limit.
- `THUMB_TIMEOUT=600` (seconds per model, 0 = no limit) and `THUMB_ISOLATE=0` (turn the helper process off; everything then runs inside the app itself, for debugging only).
- `THUMB_MAX_TRIS=250000` (default): models with more triangles are thinned out for the thumbnail. A thumbnail is 384 px, so the difference is not visible, but a model of 1 million triangles is well over 4x faster this way.
- Let the PC do the heavy work: run Modelarr locally on the whole share, then copy the `config` folder to the NAS and use "Change path" under Media management. The thumbnails stay valid.
