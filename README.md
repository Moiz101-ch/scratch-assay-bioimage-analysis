# Scratch Assay Bioimage Analysis (TScratch / BBBC019)

Scratch assay time-lapse analysis (TScratch / BBBC019) with classical preprocessing, segmentation, and migration metrics.

**GitHub:** https://github.com/Moiz101-ch/scratch-assay-bioimage-analysis

---

## What’s in this project (based on the provided notebook)

This repository follows the workflow implemented in `TScratch_scratch_assay.ipynb`:

1. **Data & Preprocessing**
   - Convert images to grayscale float `[0, 1]`
   - Illumination correction using morphological opening (background subtraction)
   - Gaussian smoothing
   - Contrast normalization via percentile rescaling

2. **Wound Segmentation**
   - Otsu thresholding (tries both “dark wound” and “bright wound” candidates)
   - Morphological cleanup (remove small objects/holes, closing)
   - Keep the largest connected component as the wound

3. **Analysis & Interpretation**
   - Wound **area** (pixels)
   - Wound **perimeter** (pixels)
   - **Roughness index**: \( perimeter^2 / (4\pi\, area) \)
   - **Closure amount** and **average closure rate** (pixels/hour)
   - Summary plots and QC overlays

---

## Requirements
- Python **3.12.0**
- Core libraries used in the notebook:
  - `numpy`, `pandas`, `matplotlib`
  - `scikit-image`

Install (pip):

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install --upgrade pip
```

---

## Data layout 

The notebook expects the TScratch images to exist at:

```
TScratch/images/*.jpg
```

### File naming convention
Images are parsed using a pattern like:

```
<experiment_name><time_in_hours>.jpg
```

Example:
- `PC21.jpg` (time = 1h)
- `PC224.jpg` (time = 24h)

### Automatic re-organization
When you run the notebook, it copies images into a structured folder:

```
data_root/TScratch/<experiment_name>/frame_000h.jpg
data_root/TScratch/<experiment_name>/frame_024h.jpg
...
```

---

## Run the notebook

Open and run:

- `TScratch_scratch_assay.ipynb`

If you use Jupyter locally:

```bash
jupyter notebook
```

Then open the notebook and run all cells top to bottom.

---

## Outputs

The notebook writes outputs under:

```
results_tscratch/
  tables/
    per_frame.csv
    summary_per_experiment.csv
  plots/
    wound_closure_scatter.png
    closure_rate_per_experiment.png
    roughness_change_per_experiment.png
  qc_overlays/
    <experiment>_<time>h.png
```

**Key tables**
- `per_frame.csv`: features per experiment *per timepoint*
- `summary_per_experiment.csv`: closure + roughness summary per experiment

---

## Notes / assumptions (from the notebook)
- Each experiment has paired images at ~0h and ~24h (or at least 2 timepoints).
- Pixel size is not provided, so all metrics are in **pixels**.
- Group labels are inferred from experiment name:
  - names starting with `starve...` → `starve`
  - names starting with `PC2...` → `PC2`
  - otherwise → `other`

---

## License
MIT License (see `LICENSE`).

---

## Author
Abdul Moiz Nazir
