---
label: "Convert, compress and edit"
icon: ":film_projector:"
order: 98
permalink: /non-rvc/ilaria-gif-maker/usage/
---

# Ilaria GIF Maker · Convert, compress and edit

[Installation and first run](installation.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1)

## Convert a clip

1. Drop a video (MP4, MKV, WebM, MOV, AVI, FLV or TS), an animation (GIF, WebP or APNG), or an image sequence (PNG, JPG or ZIP) into the queue.
2. Use the two timeline handles to set the start and end. Scrub to inspect the cut, then drag the crop box or use **Auto-Crop Black Bars** if needed.
3. Click **Convert Now**. The default **Original Quality (Keep Resolution · Source FPS)** retains the source dimensions and frame rate and uses a two-pass Bayer palette workflow. Eligible videos are split into chunks and encoded across CPU cores using a shared palette.
4. Preview the output frame by frame or copy the finished GIF to the Windows clipboard. Enable **Instant Convert on Drop** when you want dropped files to start converting immediately.

## Compress an existing GIF

Open **Compress GIF** and compare the presets. **Lossless (Zero Loss)** applies Gifsicle optimization and keeps the resolution, frame rate and pixels. **Visually Lossless HD** uses light lossy compression and caps the output at 720p and 30 fps. It preserves dimensions and frame rates already below those caps.

For a file-size budget, try **Compact Web (< 2 MB)** or use the target MB setting in **Advanced Options**. The optimizer can reduce palette colors, frame rate and dimensions in multiple passes. Advanced options also include dithering, frame dropping and deduplication. Check the actual file size and preview before sharing.

## Edit and export

- Adjust speed, reverse playback, create a boomerang or blend the loop seam with **Seamless Crossfade Loop**.
- Add a watermark, timed text or permanent subtitles from SRT, ASS or VTT. Use the censor box to blur, pixelate or cover an area.
- In **Frame Studio**, reorder, duplicate or disable frames and set individual frame delays. Use **Combiner** to concatenate clips or arrange them horizontally, vertically or in a 2×2 grid.
- Choose GIF, animated WebP, APNG, animated AVIF, MP4 (H.264 or H.265), WebM (VP9), a PNG sprite sheet with JSON metadata, or a PNG, JPG or WebP frame sequence.
