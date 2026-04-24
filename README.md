# CRIC Inference with Cx22 Ensemble

This repository contains a Jupyter notebook to run **semantic segmentation inference** (nucleus + cytoplasm masks) on the **CRIC** cervical cell dataset using an **ensemble of Cx22 models**.

## What is included / not included

Included:
- `CRIC_Inference.ipynb` (clean notebook, no embedded outputs)
- `cervical_cell_sem_seg/libs/` (minimal code needed for model loading + inference)
- `requirements.txt`

Not included (by design):
- The CRIC dataset (`CRIC/`) (large)
- Model checkpoints (`*.pth`) (large)
- Any generated outputs (`outputs_cric_inference/`)

## Expected folder structure

Clone this repo and create/place the following folders next to the notebook:

```
cric-inference-cx22-ensemble/
  CRIC/
    classifications.csv
    ... images ...
  cervical_cell_sem_seg/
    libs/
    trained_models/
      trained_models/
        imagenet_encoder/
          nuc_ins/
            <model_dir>/*.pth
          cyto_ins/
            <model_dir>/*.pth
  CRIC_Inference.ipynb
  outputs_cric_inference/   (created automatically)
```

Notes:
- Run Jupyter **from the repository root** so relative paths like `CRIC/` and `cervical_cell_sem_seg/` resolve correctly.
- If no GPU is available, the notebook runs on **CPU** (slower).

## Setup

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
pip install -r requirements.txt
jupyter notebook
```

Open `CRIC_Inference.ipynb` and run cells in order.

## Troubleshooting

- `Loaded: nuc=0, cyto=0`: usually indicates a **path / working-directory** issue or missing `*.pth` files.
- If a checkpoint fails to load, verify it is fully downloaded and that your PyTorch / dependencies match.

## Credits

This notebook orchestrates inference using the code structure from the Cx22 CRIC segmentation project (`cervical_cell_sem_seg`).
