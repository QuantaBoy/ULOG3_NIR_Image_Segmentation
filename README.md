# ULOG3 — NIR Image Segmentation

Segmenting **water** and **land** in Near-Infrared (NIR) satellite images with a CNN, and calculating how much of each image is water vs land.

![Sample result](assets/test2_mask.png)

## What we're doing

In NIR images, water absorbs the light and looks dark, while land reflects it and looks bright. We use that contrast to train a model that produces a water/land mask for any NIR satellite tile.

## Approach

1. **Data:** Sentinel NIR satellite images (`.tif`), split 70/15/15 into train/validation/test.
2. **Preprocessing:** extract the NIR band, normalize it to 0–255 and resize to 256×256.
3. **Labels:** masks are generated automatically with Otsu thresholding (dark = water, bright = land), so no manual labelling is needed.
4. **Model:** a lightweight CNN encoder–decoder (Conv + BatchNorm + Pooling / UpSampling) with a sigmoid output, trained with binary cross-entropy and Adam.
5. **Output:** the predicted mask is thresholded at 0.5, and the water and land area percentages are calculated.

![Stats](assets/test2_stats.png)

## Files

| File | Description |
|---|---|
| `Model.ipynb` | Training and testing notebook |
| `WaterLand_Segmentation_CNN_Only.h5` | Trained model |
| `Report_NIR_Image_Process.docx` | Project report |

## Run

```bash
pip install -r requirements.txt
jupyter notebook Model.ipynb
```

## Author

**Mohammed Riyan H** — ULOG3 Image Processing Team
