# Brain hemorrhage detection with SwinUNETR and MedSAM2

This [Jupyter notebook](ICH_SwinUNETR_MedSAM2_v3.ipynb) segments intracranial hemorrhage in 3D head CT scans. SwinUNETR predicts a mask, and an optional MedSAM2 step refines candidate regions. The notebook uses the mask to estimate hemorrhage volume in milliliters and flag positive scans.

[Open in Google Colab](https://colab.research.google.com/github/junejareedhima/brain-hemorrhage-detection/blob/main/ICH_SwinUNETR_MedSAM2_v3.ipynb) · [Try the synthetic example](#try-the-synthetic-example) · [Use your own scans](#use-your-own-scans)

> **Research and education only.** This project has not been validated for clinical diagnosis. The repository includes code and an example figure. Training data and trained model weights are excluded.

## Example segmentations

Each row shows a CT slice, its reference mask and the SwinUNETR prediction. **Yellow** marks overlap with the reference, **red** marks missed regions and **blue** marks false positives.

[![Four CT cases comparing reference masks with SwinUNETR overlays. The 3D Dice scores are 0.653, 0.744, 0.625 and 0.467.](swinunetr-examples.svg)](swinunetr-examples.svg)

The scores on the right measure overlap across each **whole 3D volume**. For example, the first case scores 0.877 on the displayed slice and 0.653 across the volume. These four examples illustrate SwinUNETR alone. They do not establish overall test performance or the effect of MedSAM2.

## Try the synthetic example

1. Open the notebook in Colab or a Jupyter environment with Python, PyTorch and NumPy. Section 0 installs missing packages, including MONAI 1.4.0 if MONAI is absent.
2. In section 1, replace the `SMOKE_TEST` assignment with `SMOKE_TEST = True` before running the notebook. Leave the project and input paths empty and use a fresh working directory.
3. Run the cells in order. This mode generates synthetic scans, trains a smaller SwinUNETR for four epochs and skips MedSAM2. Inspect the results under `smoke_project/runs/smoke_run/`.

## Use your own scans

Set `SMOKE_TEST = False` and choose a separate `PROJECT_DIR` in section 1. Place paired NIfTI files under that directory using matching case IDs.

| Input | Example relative path |
| --- | --- |
| Head CT | `data/imagesTr/case_001_0000.nii.gz` |
| Segmentation mask | `data/labelsTr/case_001.nii.gz` |

- Verify the numeric labels against `CLASS_NAMES`. The default subtype order after background is EDH, IPH, IVH, SAH and SDH. Binary masks also work.
- Set `PATIENT_ID_REGEX` if a patient has multiple scans. By default, the notebook treats each case ID as a separate patient.
- The notebook pools any `imagesTs` and `labelsTs` pairs with the training inputs before creating a new 70/15/15 split. Keep any external holdout outside the discovery folders.
- For MedSAM2, use a CUDA GPU with Git, Bash and network access. Section 12 defines the setup routine. Check section 14 for confirmation that the predictor loaded. If setup fails, the notebook continues with SwinUNETR alone.

## How the models work together

1. **Segment.** SwinUNETR trains on 3D patches and combines overlapping windows at inference. Post-processing filters candidate regions by probability, size and CT intensity.
2. **Refine.** For each eligible region, the notebook prompts MedSAM2 with a box on the largest axial cross-section and propagates the mask in both directions.
3. **Compare.** Validation selects between SwinUNETR alone, the intersection of both masks and a voting rule that retains high-confidence SwinUNETR predictions.
4. **Evaluate.** The notebook saves the selected thresholds and fusion rule in `operating_point.json` before evaluating the held-out patients. The test step locks after completion by default.

## Outputs

Under `runs/<RUN_NAME>/`, look for `checkpoints/best_ema.pt`, `metrics/summary_test.csv`, `predictions/` and `figures/`. After training and calibration, section 17 provides `predict_case()` for a new scan.

Keep private scans, identifiers and run outputs outside the repository. Clear notebook outputs before sharing a run.

### Model implementations

- [MONAI](https://github.com/Project-MONAI/MONAI) supplies SwinUNETR, the training loss and sliding-window inference.
- [MedSAM2](https://github.com/bowang-lab/MedSAM2) supplies the optional prompt-based refinement model.
