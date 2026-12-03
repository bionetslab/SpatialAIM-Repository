# 🎯 SpatialAIM — Annotation-Independent Mapping

**Quick install**

```bash
# Install from PyPi
pip install spatial-aim
# Run GUI
spatialaim gui
```

---

**SpatialAIM** maps an **(un)annotated** scRNA-seq reference (scRNA) onto single-cell-resolution spatial transcriptomics (ST) in a **GUI** or **CLI**. For a scRNA/ST pair it:

1. **Over-clusters** the scRNA reference once with Leiden into `L` start clusters.
2. Builds **one agglomeration tree** over those start clusters.
3. **Sweeps `K`**: for every `K` in `(1,L)` it cuts the tree into `K` cell states and assigns **exactly one** to each spot, reconstructing spot expression from the state profiles.
4. **Finds best `K`**: computes metrics (reconstruction quality, spatial coherence and transcriptional coherence) and helps the user find the most sensible cell state granularity via an interactive GUI.

The spot→state step is **modular**. In principle, any scRNA to ST alignment tool can be used here.
We implement two baseline mappers (`nearest_centroid`, `wann`) and three reference mappers (`tangram`,  `tacco`, `dot`).
You are invited to add and try out your mapper of choice!

If you also want to start Step 1 from your own annotations,
`--annotation` runs the sweep a second time (once per annotation) with an existing annotation's `L` cell types as the start clusters.

![aim_figure](https://raw.githubusercontent.com/domipysch/SpatialAIM-Repository/main/docs/figure_1.png)

## Outline

- [Why SpatialAIM?](#why-spatialaim)
- [Input data format](#input-data-format)
- [For users](#for-users)
- [Further documentation](#further-documentation)

## Why SpatialAIM?

Conventional mapping methods blindly map a **pre-annotated** scRNA reference onto spots, even if there is not enough signal in the spatial data to reliably distinguish between them.
The hierarchical cell type clustering is based on both the scRNA and the ST data at hand. The user can find a cell type granularity that can be mapped reliably.

![aim_gui](https://raw.githubusercontent.com/domipysch/SpatialAIM-Repository/main/docs/aim_gui.gif)

## Input data format

To run SpatialAIM, you need a pair of a scRNA dataset and a ST dataset, both as raw counts in `.h5ad` format.

- **scRNA `<Name>.h5ad`**: `X` = raw counts (cells × genes);  `var_names` = **uppercase** gene symbols.
- **ST `<Name>.h5ad`**: `X` = raw counts (spots × genes);  `var_names` = **uppercase** gene symbols; `obsm["spatial"]` = (x, y)-coordinates of the spots: (n_spots × 2).

To process many pairs at once, see [Batch processing](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/batch_processing.md).

## For users

### Installation

SpatialAIM is on PyPI and needs Python ≥ 3.11. Pick one of the three:

**venv (pip)**
```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install spatial-aim
```

**pixi**
```bash
pixi init spatialaim && cd spatialaim
pixi add "python>=3.11"
pixi add --pypi spatial-aim
pixi shell                       # or prefix each command with `pixi run`
```

**conda**
```bash
conda create -n spatialaim python=3.12 pip
conda activate spatialaim
pip install spatial-aim
```

This installs the command `spatialaim`, with subcommands (`spatialaim --help`).
You can now already run `spatialaim` with the baseline mappers (nearest-centroid, wann).

To use the reference aligners (Tangram, TACCO, DOT), you additionally need conda and one environment per aligner: see [Reference aligners](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/reference_aligners.md).

### Validate a dataset pair (`spatialaim validate`)

Check whether your data meets the main requirements.

```bash
spatialaim validate --scdata path/to/sc.h5ad --stdata path/to/st.h5ad [--segmentation path/to/mask.tif]
```

Validating every pair of a `pairs.csv` and the full list of checks: [Validation](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/validation.md).

### Run via GUI (`spatialaim gui`)

Interactive [Streamlit](https://streamlit.io) app to run SpatialAIM from the browser and interactively browse the results for one scRNA/ST pair without using the terminal.

```bash
spatialaim gui [--server_port 8501]
```

How to use it, the result pages and the optional segmentation mask: [GUI](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/gui.md).

### Run via CLI (`spatialaim run`)

```bash
spatialaim run --scdata path/to/sc.h5ad --stdata path/to/st.h5ad --output_dir path/to/out_dir
```

All options (mapper, linkage, annotations, batch mode) and the output layout: [CLI](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/cli.md).

## Further documentation

- [Batch processing](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/batch_processing.md): data layout for many pairs
- [Validation](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/validation.md): what `spatialaim validate` checks
- [Reference aligners](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/reference_aligners.md): conda environments for Tangram, TACCO and DOT
- [GUI](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/gui.md): using the GUI and its result pages
- [CLI](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/cli.md): every `spatialaim run` option and the output layout
- [For developers](https://github.com/domipysch/SpatialAIM-Repository/blob/main/docs/development.md): dev environment, adding a reference aligner or a criterion

## Feedback & Contributions

We would love to improve this open-source tool together with you.
If you have ideas on how to make SpatialAIM more useful to the community,
feel free to get into contact with us via mail at [dominik.pysch@fau.de](mailto:dominik.pysch@fau.de).

