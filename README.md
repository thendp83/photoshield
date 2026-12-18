# GuardPix

Free, browser-based photo privacy editor: mosaic, blur or mask faces, licence plates and
addresses, then save a clean JPEG with **all EXIF and GPS metadata removed**.

**Live:** https://guardpix.pages.dev/ (GitHub Pages mirror: https://thendp83.github.io/photoshield/)

## What it does

- **100% local processing** — every pixel is handled in the browser's canvas. No upload, no
  server, no tracking, no account.
- **Mosaic / blur / mask brush** — adjustable brush size, block size and blur strength, with
  undo, press-and-hold compare against the original, and zoom.
- **Metadata stripping** — the image info panel shows dimensions, GPS location, camera model
  and capture time, and every metadata field is rewritten out of the exported file.
- **SNS safe-zone previews** — frame tools for aspect ratio, background, photo scale and
  margin, with feed / reel / thumbnail overlays so key subjects stay clear of where apps
  crop and cover the photo.
- **Korean / English interface** — KR · EN toggle in the header.

## Run it

Single self-contained file, no build step and no dependencies:

```
open index.html
```

Any static host will serve it as-is.
