# Batch processing

SpatialAIM also supports batch processing of multiple pairs.
Organise the data relationally the following way so one scRNA reference can be reused across many ST slices:

```
DATA/
├── scRNA/
│   ├── index.csv          # one row per scRNA dataset
│   └── <scName>.h5ad
├── ST/
│   ├── index.csv          # one row per ST dataset
│   ├── <stName>.h5ad
│   └── Segmentation/      # optional cell segmentation masks (index.csv column `Segmentation`)
└── pairs.csv              # links scRNA ↔ ST: PairID, scName, stName, …
```

See [`sample_dataset/`](../sample_dataset) for a minimal example.

## Validate all pairs

```bash
spatialaim validate --pairs_csv path/to/DATA/pairs.csv
```

Every dataset referenced in `pairs.csv` is validated once, and every pair against its shared genes.
If an `index.csv` sits next to the `.h5ad` files, its recorded counts and cell-type keys are cross-checked as well.
The full list of checks: [Validation](validation.md).

## Run all pairs

```bash
spatialaim run --pairs_csv path/to/DATA/pairs.csv \
		--sc_dir path/to/DATA/scRNA \
		--st_dir path/to/DATA/ST \
		--output_dir path/to/out_dir
```

All options and the output layout: [CLI](cli.md#batch-mode).
