# Snowden Fetch

Desktop app for Linux (x86_64) and Windows (x64) to save your own or permitted online videos, audio, and captions for offline use. Built with Qt and yt-dlp.

Up to version 3.3.2 this app was called "Snowden Fetch Lite". From 3.4.0 it is just "Snowden Fetch". Settings and the queue carry over.

## Download

Get the files from [Releases](../../releases/latest):

| System | File |
|---|---|
| Linux | `Snowden-Fetch-3.5.0-x86_64.AppImage` |
| Windows 10/11 | `Snowden-Fetch-3.5.0-windows-x64.zip` |

Each file has a `.sha256` file for verification.

## Run on Linux

```
sha256sum -c Snowden-Fetch-3.5.0-x86_64.AppImage.sha256
chmod +x Snowden-Fetch-3.5.0-x86_64.AppImage
./Snowden-Fetch-3.5.0-x86_64.AppImage
```

No FUSE? Use `./Snowden-Fetch-3.5.0-x86_64.AppImage --appimage-extract-and-run`.

## Run on Windows

1. Extract the zip.
2. Open the `Snowden-Fetch` folder and run `snowden-fetch.exe`.
3. If SmartScreen appears, click **More info > Run anyway** (the app is not code-signed).

## First launch

Open **Komponen > Siapkan komponen**. The app downloads FFmpeg, ffprobe, and Deno from their official release URLs and checks their SHA256 checksums.

## Updates

From 3.5.0 the app updates itself. On start it asks GitHub for the latest release. If there is a newer one, click **Perbarui sekarang**: it downloads, checks the SHA256, closes for a moment, and opens again. Nothing is downloaded before that click, and a running queue is never interrupted.

- On 3.4.2 or older, download the new version by hand one last time.
- Keep the app in a folder you can write to, such as Documents.
- On Linux the file keeps its current name, so shortcuts still work.
- Set `SNOWDEN_NO_UPDATE=1` to turn the check off.

## Notes

- Paste video links one per line, or a single playlist URL.
- Music downloads (MP3/M4A) get a square cover: the 16:9 video thumbnail is center-cropped before it is embedded.
- Set `SNOWDEN_REDUCED_MOTION=1` to turn off interface animations.
- Version 3.0.0 has a broken component setup (checksum mismatch). Use 3.0.1 or later.
- Only download content you own or have permission to save. Respect each site's terms of service and copyright.
- Third-party components keep their own licenses (yt-dlp: Unlicense, FFmpeg: GPL, Deno: MIT, Qt: LGPL).
