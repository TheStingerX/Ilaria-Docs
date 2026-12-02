---
label: "Installation and first run"
icon: ":cd:"
order: 99
permalink: /non-rvc/ilaria-gif-maker/installation/
---

# Ilaria GIF Maker · Installation and first run

[Convert, compress and edit](usage.md) · [GitHub](https://github.com/TheStingerX/Ilaria-Gif-Maker) · [v1.0.0](https://github.com/TheStingerX/Ilaria-Gif-Maker/releases/tag/v1) · [Windows ZIP](https://huggingface.co/TheStinger/Ilaria-Gif-Maker/resolve/main/Ilaria-Gif-Maker%20v1.zip?download=true)

Ilaria GIF Maker is a Windows desktop app for converting videos into GIFs, compressing existing GIFs and editing animations.

## Run the portable package

1. Download `Ilaria-Gif-Maker v1.zip` from Hugging Face.
2. Extract the entire archive to a folder where you can write files.
3. Open `Ilaria Gif Maker.exe` in the extracted folder. The package includes an isolated Python 3.11 runtime, PySide6, Pillow, FFmpeg, FFprobe and Gifsicle.

## Run from source

1. Install 64-bit Python 3.11, 3.12 or 3.13 and download the GitHub source.
2. Run `App\Setup.cmd`. It creates `App\.venv`, installs PySide6 Essentials and Pillow, and builds the launcher if the Windows C# compiler is available.
3. Open `Ilaria Gif Maker.exe` from the repository root or use `App\Start Ilaria Gif Maker.cmd`.
4. Under **Advanced Settings** → **Presets & System**, download or update FFmpeg, FFprobe and Gifsicle as needed. FFprobe reads media properties, FFmpeg handles conversion and Gifsicle optimizes GIFs.

## Check the first launch

Drop a short MP4 into the queue and click **Convert Now**. Open the resulting GIF in the preview and check the framing and motion before converting a batch. If the launcher was missing after source setup, run the start script from step 3.
