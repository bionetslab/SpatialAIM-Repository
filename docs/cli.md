# Run via CLI (`spatialaim run`)

Run SpatialAIM via CLI on a single pair or in batch mode.

## Mapper

The spot→state mapper is chosen with argument `--mapping`:

- **`nearest_centroid`** (default): Per spot, select the cell state by highest cosine similarity between the state's centroid and the spot's expression. One-hot assignment by default.
- **`wann`**: Weighted Adaptive Nearest Neighbor (Di Salvo et al., TMLR 2025): each reference cell gets a label-reliability score; each spot inherits the neighbourhood size of its nearest reference cell and votes over its nearest neighbours (labelled single reference cells by cosine distance) weighted by reliability.
- **`tangram` / `tacco` / `dot`**: delegate the spot→state step to given external aligner (one alignment per `K`, run in its own conda env; slower). Requires the corresponding reference env (see [Reference aligners](reference_aligners.md)).

## Linkage

The linkage of the agglomeration tree over the start clusters is chosen with `--linkage_method`:

- **`average`** (default): UPGMA — average pairwise distance; no size term, tends to peel small tight groups off a growing dominant state.
- **`ward`**: Ward's criterion (R's `ward.D`); carries a size term and tends to produce balanced states.

## Start clusters

The **start clusters** the tree is built over come from the Leiden over-clustering.
Pass `--annotation <obs_column> [<obs_column> ...]` to additionally start from pre-existing annotations: the sweep then runs once from the Leiden clusters
and once per annotation, whose cell types become the start clusters (`K` sweeps from the number of annotated types down).
Every annotation must label every cell; a missing column or an unlabelled cell is an error (in batch mode, that pair fails).
`--no_leiden_start` skips the Leiden sweep, so only the `--annotation` starts run (the reference scaffold is still built or reused).

**Annotation-based baseline:** there is no separate command for it: `spatialaim run --annotation <obs_column>` covers it.
The annotated types become the start clusters, and the sweep's **`K` = number-of-types** level is the baseline.

## Single pair

```bash
spatialaim run --scdata path/to/sc.h5ad \
		--stdata path/to/st.h5ad \
		--output_dir path/to/out_dir \
		[--segmentation path/to/mask.tif] \
		[--mapping nearest_centroid|wann|tangram|tacco|dot] \
		[--linkage_method average|ward] \
		[--annotation <obs_column> ...] [--no_leiden_start] \
		[--leiden_resolution 3.0] \
		[--k_min 1] [--k_max <L>] [--k_step 1] \
		[--logging verbose]
```

`--segmentation` is the ST slice's optional cell segmentation mask; with it the analysis also scores **shape consistency** (column `shape` of `k_comparison.csv`), without it that score is NaN.

## Batch mode

All pairs in `pairs.csv`, laid out as in [Batch processing](batch_processing.md). Each slice's mask is taken from the `Segmentation` column of `ST/index.csv` (file in `ST/Segmentation/`), if set.

```bash
spatialaim run --pairs_csv path/to/pairs.csv \
		--sc_dir path/to/scRNA \
		--st_dir path/to/ST \
		--output_dir path/to/out_dir \
		[--mapping nearest_centroid|wann|tangram|tacco|dot] \
		[--linkage_method average|ward] \
		[--annotation <obs_column> ...] [--no_leiden_start] \
		[--leiden_resolution 3.0] \
		[--k_min 1] [--k_max <L>] [--k_step 1] \
		[--logging verbose]
```

Each pair is written to `<out_dir>/<PairID>_<scName>__<stName>/`.

## Output layout

Per pair:

```
<out_dir>/
├── reference_scaffold.h5ad        # cached reference preparation, shared by all starts and mappers
├── timing.csv                     # wall-clock seconds of the scaffold read or build (last call)
├── cell_shape_features.csv        # only with a segmentation mask: area, eccentricity, solidity per cell
└── <start>/                       # leiden/, plus annotation_<obs_column>/ per --annotation
    ├── start_clustering.h5ad      # each reference cell's start cluster (shared by the mappers)
    └── <mapping>/                 # one folder per mapper, e.g. nearest_centroid/
        ├── config.yaml            # the run's settings (start_from_annotation: this start)
        ├── k_<kkk>/               # one folder per K
        │   ├── spot_to_state_mapping_soft.h5ad   # the mapping P (spots × K), plus confidence if the mapper has one
        │   ├── start_cluster_to_state.csv        # which state each start cluster belongs to
        │   └── analysis/                         # the metrics for this K (the GUI plots them)
        ├── k_comparison.csv       # one row per K: all metrics and the K-selection scores
        ├── k_selection.json       # the suggested K: per criterion, on all criteria and per combination of them
        └── timing.csv             # wall-clock seconds per K of the mapping and of the analysis
```

## Sample-dataset example

```bash
spatialaim run \
	--scdata     sample_dataset/scRNA/sample_sc.h5ad \
	--stdata     sample_dataset/ST/sample_st.h5ad \
	--output_dir sample_output/sample
```

> The sample dataset is for sample usage only, it has no meaning.
