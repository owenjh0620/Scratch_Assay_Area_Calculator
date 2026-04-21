# 🔬 Scratch Assay Area Calculator

Automated measurement of scratch / wound areas in microscopy images using a fine-tuned **Mask R-CNN** (Detectron2) instance segmentation model. Upload a single image or an entire folder and receive a CSV of scratch areas in **µm²** in seconds.

---

## Overview

The scratch assay (wound healing assay) is a standard technique in cell biology for quantifying cell migration and proliferation. This tool replaces tedious manual measurement in ImageJ with a fully automated pipeline:

1. A Mask R-CNN model segments the scratch region in each image
2. The pixel-area of the mask is converted to physical area using a user-supplied µm/px factor
3. Results are written to a CSV file ready for downstream statistical analysis

---

## Repository Structure

```
Scratch_Assay_Area_Calculator/
│
├── Easy_area_Calculation.ipynb       # Main inference notebook (start here)
├── Mask_R-CNN_v2.ipynb               # Model training notebook
│
├── R_CNN-Model_v2/
│   └── model_output/
│       └── model_final.pth           # Trained model weights (see Download below)
│
└── README.md
```

---

## Quick Start

### Prerequisites
- A Google account with Google Drive
- A Google Colab session set to **GPU runtime**
  (`Runtime → Change runtime type → T4 GPU`)

### 1. Get the model weights

The trained weights file (`model_final.pth`, ~330 MB) exceeds GitHub's upload limit and is hosted separately. Download it and place it in your Google Drive at the path shown in Section 1c of the notebook.

> **Download:** *(add your Google Drive / Hugging Face / Release link here)*

### 2. Open the inference notebook

Open `Easy_area_Calculation.ipynb` in Google Colab and run the sections in order:

| Section | What it does |
|---|---|
| **1a** | Mounts your Google Drive |
| **1b** | Installs Detectron2, Gradio, and other dependencies |
| **1c** | Loads the trained model — **update `MODEL_WEIGHTS_PATH`** to your Drive path |
| **2** | Launches the interactive analysis UI |

### 3. Run the analysis UI

After Section 2 runs, a Gradio interface appears with three fields:

| Field | Description | Example |
|---|---|---|
| **Input Path** | Single image file or folder of images | `/content/drive/MyDrive/my_images/` |
| **µm per pixel** | Pixel-to-micrometer conversion for your microscope | `0.65` |
| **Output CSV Path** | Where to save results | `/content/drive/MyDrive/results/areas.csv` |

Click **▶ Run Analysis** and results appear in the table below. The CSV is saved automatically to your Drive.

---

## Output Format

The output CSV contains one row per image:

| Image File | Scratch Area (µm²) | Status |
|---|---|---|
| img_001.jpg | 200797.35 | OK |
| img_002.jpg | 195874.80 | OK |
| img_003.jpg | 0.0 | No mask detected |

`No mask detected` means the model did not find a scratch in that image above the confidence threshold (default `0.5`). Try lowering `SCORE_THRESH_TEST` in Section 1c if you expect detections to be missed.

---

## Supported Image Formats

`.png` `.jpg` `.jpeg` `.tif` `.tiff` `.bmp`

---

## Training Your Own Model

Use `Mask_R-CNN_v2.ipynb` to fine-tune the model on your own annotated dataset.

### Dataset Requirements

- Images paired with annotations in **COCO JSON format**
- Recommended annotation tool: [Roboflow](https://roboflow.com) (export as *COCO Instance Segmentation*)
- Split into `train/` and `val/` folders, each containing:
  - `_annotations.coco.json`
  - `images/`

### Training Steps

1. Upload your dataset to Google Drive
2. Open `Mask_R-CNN_v2.ipynb` in Colab (GPU runtime required)
3. In **Section 3a**, update the dataset paths and confirm the hyperparameters:

| Parameter | Default | Notes |
|---|---|---|
| `MAX_ITER` | 3000 | Increase for larger datasets |
| `BASE_LR` | 0.00025 | Standard Detectron2 default |
| `IMS_PER_BATCH` | 2 | Reduce to 1 if GPU runs out of memory |
| `LR_STEPS` | (2000, 2500) | Iterations where LR decays by 10× |

4. Run **3b** (register datasets) → **3c** (train) → **3d** (save to Drive)
5. Training takes ~22 minutes on a T4 GPU for 3000 iterations
6. Update `MODEL_WEIGHTS_PATH` in the inference notebook to the saved `model_final.pth`

---

## Model Details

| Property | Value |
|---|---|
| Architecture | Mask R-CNN — ResNet-50 + FPN |
| Backbone weights | COCO pre-trained (fine-tuned) |
| Framework | [Detectron2](https://github.com/facebookresearch/detectron2) |
| Classes | 1 (scratch / wound region) |
| Input resolution | Variable (resized to shortest edge 800px) |
| Confidence threshold | 0.5 (adjustable) |

---

## Dependencies

All dependencies are installed automatically by the notebook. For reference:

- [Detectron2](https://github.com/facebookresearch/detectron2)
- [Gradio](https://gradio.app)
- NumPy, OpenCV, pandas, matplotlib

---

## Citation

If you use this tool in your research, please cite it as:

```
Hartshorn, O. (2025). Scratch Assay Area Calculator [Software].
GitHub: https://github.com/owenjh0620/Scratch_Assay_Area_Calculator
```

---

## License

MIT License — see `LICENSE` for details.
