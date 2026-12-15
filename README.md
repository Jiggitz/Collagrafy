# Collagrafy

Photo collage maker for Windows. Up to 100 photos, any shape, full-resolution export.

* Run from source: `pip install -r requirements.txt` then `python run_collagrafy.py`
* Build the installer: run `build.bat` (needs Python 3.10+ and Inno Setup 6).
  Output: `installer\Collagrafy-Setup-1.3.1.exe`. Uninstall from Windows Settings > Apps.

Everything runs offline; photos are never uploaded or filtered.

Photo lab prints (v1.2.2): Export > Output size > Photo lab print makes a file at the exact size labs
expect (wallet, 4×4, 4×6, 5×5, 5×7, 8×8, 8×10, 8×12, 11×14, 12×12, 12×18, 16×20, 16×24, 20×30, 24×36 in,
300 DPI). Rectangle collages re-flow to the print's proportions; other shapes are centered on it.

Photo Printing (v1.3.1): the "Photo Printing" button on the Arrange step turns every photo into its own
print (4×6 in, the standard US photo print, by default). Each photo can be cropped to fill or fitted whole
with a border; drag to reframe, wheel to zoom. DPI and file type sit under "Advanced" (default 300 DPI).
Demo: 15 photos, 2,000 px, watermark.

Tutorial and welcome (v1.3.1): ☰ menu > Tutorial. A welcome popup shows on the first launch after each
install or update (the installer writes HKCU\Software\Collagrafy\InstallStamp). Sample photos in
collagrafy/assets/samples are from Unsplash (Unsplash License, see CREDITS.txt there);
`tools/make_tutorial_shots.py` regenerates the tutorial pictures.

## Demo / Premium (v1.2)

* Demo: 15 photos, exports up to 2,000 px with a watermark, JPG/PNG only. Rectangle/Square shapes, Mosaic (rows) and Uniform grid layouts. Premium: everything, no watermark.
* Premium unlock codes (`CGF…`, and older `CMK…` codes from the Colmake name) are Ed25519-signed with the owner's private key
  in `keys\private_key.pem` (created automatically by `build.bat` the first time). The app ships only
  the public key (`collagrafy\public_key.py`). **Back up `keys\` privately. If it is lost, existing codes
  still work but you can't make new ones; if it leaks, anyone can make codes.**
* Make codes: double-click `KeyMaker.bat` (or `python tools\keymaker.py premium buyer@email.com`).
* Store placeholder: `https://collagrafy.com/buy`. When the shop is live, have its "order paid"
  webhook call `make_premium_code(email)` (see `tools/store_webhook_example.py`) and email the code.

Watermark font: Pacifico by The Pacifico Project Authors, SIL Open Font License 1.1 (collagrafy/assets/fonts/Pacifico-OFL.txt).
