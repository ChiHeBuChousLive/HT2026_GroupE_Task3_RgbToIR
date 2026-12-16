# RGB-to-Thermal Video Generation

This project combines **TherA** and **Wan VACE** to generate thermal-infrared (IR) videos from RGB images and videos.

### RGB video:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/37445c2a-303a-4d33-9547-a943f067ee4f" />

### 1.wan2.1 1b:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/0e77657a-76a9-4b5a-9560-6e24e029190d" />

### 2.wan2.1 14b:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6eb6d96d-ac9f-4296-9557-fdf25110f129" />

### 3.Happy wan:

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e9c55f58-9426-4509-a2f3-9c4c195adf14" />



## Workflow

1. **RGB-to-IR:** Use TherA to convert an RGB image into a thermal IR reference image.
2. **IR video generation:** Use the generated IR image to guide Wan VACE in producing a thermal-style video from an input video or conditioning images.

The two stages can also be used independently.

## Files

| File | Description |
|---|---|
| `thera_kaggle.ipynb` | Kaggle notebook for RGB-to-IR conversion with TherA. |
| `wan_vace_thermal_kaggle.ipynb` | Kaggle notebook for thermal video generation with Wan VACE. |
|                                 |                                                             |

## Usage

Run the notebooks in Kaggle, from top to bottom.

### 1. Generate an IR reference image

Open `thera_kaggle.ipynb`, upload an RGB image (or set `INPUT_IMAGE_PATH`), and select a palette: `SUNNY`, `CLOUDY`, `RAINY`, or `NIGHT`.

The output is saved as:

```text
/kaggle/working/thermal_output.png
```

### 2. Generate a thermal video

Open `wan_vace_thermal_kaggle.ipynb` and select the model in the configuration cell:

```python
MODEL_SIZE = "1.3B"  # or "14B"
```

Set the input video and IR reference image paths to match your Kaggle dataset. You can also configure start/end images for image-conditioned experiments.

All image and video-frame inputs are converted to three-channel grayscale RGB before inference (`R = G = B`). The black/white mask meaning is preserved.

Generated videos and experiment results are saved under:

```text
/kaggle/working/
```

## Requirements

- Kaggle Notebook with GPU enabled
- Kaggle Internet access enabled for downloading repositories and model weights.
- Input images and videos added as Kaggle datasets, with paths configured in the notebooks.

## Models

- [TherA – GitHub](https://github.com/donkeymouse/TherA) · [Hugging Face weights](https://huggingface.co/donkeymouse/TherA)
- [Wan 2.1 VACE 1.3B](https://huggingface.co/Wan-AI/Wan2.1-VACE-1.3B-diffusers)
- [Wan 2.1 VACE 14B](https://huggingface.co/Wan-AI/Wan2.1-VACE-14B-diffusers)
