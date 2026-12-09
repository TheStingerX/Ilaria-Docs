---
label: "Use Ilaria Image Studio"
icon: ":mag:"
order: 97
permalink: /non-rvc/ilaria-image-upscaler/usage/
---

# Use Ilaria Image Studio

## Open and enhance an image

1. Click **Open image…** or drag one image into the window. Supported inputs include PNG, JPEG, WebP, BMP and TIFF.
2. Select a **Model profile**, **Scale** and **Output format**. Use **Download checkpoint** if it appears, then click **Enhance image**.
3. Drag the divider in **Preview** to compare the original and the result. Inspect fine textures, outlines and faces before saving.
4. Click **Save…**, choose a destination and save as PNG, JPEG or WebP. The preview is temporary. If you change processing settings or output format, click **Enhance image** again to generate a matching result.

## Choose a model and scale

| Input or goal | Profile and controls |
| --- | --- |
| General photography | Start with **Photos**. Adjust **Denoise** and compare the effect on grain and fine detail. |
| Anime, cartoons and line art | Try **Anime / Cartoons** or **RealESRGAN_x4plus_anime_6B**, then inspect thin lines and flat colors. |
| A fixed scale on CPU | **FSRCNN**, **FSRCNN-small** and **ESPCN** have separate 2×, 3× and 4× profiles. **LapSRN** offers 2×, 4× and 8× profiles. |
| Faces | Enable **Restore faces (GFPGAN 1.3)**, download the additional weights if prompted, then check facial details in the preview. |

The Real-ESRGAN and RealESRNet profiles offer 1× to 6× output. At 1× the output dimensions stay the same. The fixed-scale models use CPU, so the device selector is disabled for them. If CUDA fails or runs out of memory with a supported model, try **CPU**, a smaller input or a lower output scale.

## Compare models and restore images

Open **Compare models** to compare upscalers and colorizers. You can download missing checkpoints directly from that dialog. To repair faces, you can use GFPGAN or CodeFormer. For black-and-white images, select a colorizer such as DeOldify Stable or DDColor.

[Installation and checkpoints](installation.md) · [Interface source](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio.py) · [Model profiles](https://github.com/TheStingerX/Ilaria-Image-Studio/blob/v1/App/studio_engine.py)
