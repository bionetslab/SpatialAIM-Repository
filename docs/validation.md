# Validation (`spatialaim validate`)

Check whether your data meets the requirements, for one pair:

```bash
spatialaim validate --scdata path/to/sc.h5ad --stdata path/to/st.h5ad [--segmentation path/to/mask.tif]
```

or for every pair of a `pairs.csv` laid out as in [Batch processing](batch_processing.md):

```bash
spatialaim validate --pairs_csv path/to/DATA/pairs.csv
```

The GUI runs the same checks as soon as both `.h5ad` paths are set.

## What is checked

- scRNA reference data alone
  - raw count matrices (no NaN values, no negative values, integer-looking, not library-size normalized or log1p'd)
  - unique uppercase gene names
- ST data alone
  - raw count matrices (no NaN values, no negative values, integer-looking, not library-size normalized or log1p'd)
  - unique uppercase gene names
  - `obsm["spatial"]` of shape `(n_spots, 2)`.
- Optional cell segmentation mask of an ST slice
  - a 2D `.tif`/`.tiff` of dtype `uint32`: `0` = background, cells labelled `1..max` without gaps (labels without a cell in the h5ad are fine)
  - the ST h5ad carries the integer `obs["segmentation_id"]` (each cell's mask label, `0` = no segmentation): non-negative, non-zero ids unique and present in the mask
  - `uns["segmentation_pixel_size_um"]` (µm per pixel) is optional - a warning if missing
- Per pair
  - the size of the shared-gene intersection
  - whether any ST spot is left all-zero by it.
- If an `index.csv` sits next to the `.h5ad` files, its recorded counts and cell-type keys are cross-checked as well.
