# Snowden Fetch Lite

Desktop app for Linux (x86_64) to save your own or permitted online videos, audio, and captions for offline use. Built with Qt and yt-dlp.

## Download

Get the AppImage from [Releases](../../releases/latest). Verify it with the `.sha256` file:

```
sha256sum -c Snowden-Fetch-3.0.0-lite-x86_64.AppImage.sha256
```

## Run

```
chmod +x Snowden-Fetch-3.0.0-lite-x86_64.AppImage
./Snowden-Fetch-3.0.0-lite-x86_64.AppImage
```

No FUSE? Use `./Snowden-Fetch-3.0.0-lite-x86_64.AppImage --appimage-extract-and-run`.

On first launch, open **Komponen > Siapkan komponen**. The app downloads FFmpeg, ffprobe, and Deno (about 200 MB) from their official release URLs and checks their SHA256 checksums.

## Notes

- Paste video links one per line, or a single playlist URL.
- Only download content you own or have permission to save. Respect each site's terms of service and copyright.
- Third-party components keep their own licenses (yt-dlp: Unlicense, FFmpeg: GPL, Deno: MIT, Qt: LGPL).
