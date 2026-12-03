# For developers

## Installation of dev environment

If you want to contribute, clone this repository and create a local conda environment.
This will include everything apart from the reference aligner methods.

```bash
conda env create -f environment.yml
conda activate spatialaim_env

# Optional: Install the SpatialAIM-CLI from local
pip install -e . --no-deps
```

To use one of the reference aligners within SpatialAIM or standalone, additionally create its conda environment: see [Reference aligners](reference_aligners.md).

## Adding another reference aligner

Reference aligners are pluggable.
Each runs the same way: a wrapper launched out-of-process in its own conda env.
The framework learns about it from a **single registry**, [`src/spatialaim/reference_aligners/registry.py`](../src/spatialaim/reference_aligners/registry.py).

Adding a reference aligner takes these steps:

**1. Add the conda environment file and create it**, e.g. `conda env create -f src/spatialaim/reference_aligners/environment_<name>.yml`.

**2. Write `src/spatialaim/reference_aligners/run_<name>.py`** satisfying the CLI API:

|            | Contract                                                                                                                                            |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Args**   | `--scdata`, `--stdata`, `--output_folder`, `--cell_type_key`                                                                                        |
| **Input**  | `scdata` carries the states/types in `obs[cell_type_key]`; `stdata` shares genes with `scdata` and has spatial coords in `obsm["spatial"]`          |
| **Output** | writes `<output_folder>/mapping_prob.h5ad` — AnnData with `obs` = spots (ST order), `var` = state/type names, `X` = float32 soft-assignment (S × T) |

Invoked with only those four args, the wrapper must reproduce its canonical mapping.
The wrapper is run by path in the aligner's env, so it must import nothing from `spatialaim`.

**3. Register it**

Add one line to `REFERENCE_ALIGNERS` ([`src/spatialaim/reference_aligners/registry.py`](../src/spatialaim/reference_aligners/registry.py)).

```python
ReferenceAligner("<name>", "<name>_env", "run_<name>.py"),
```

It is then selectable everywhere automatically:

- `spatialaim gui` (it will be selectable in the sidebar)
- `spatialaim run --mapping <name>` (as an SpatialAIM reference mapper, one alignment per `K`) — including the `--annotation` starts, where it maps onto a pre-existing annotation

**4. Create PR**

Create a PR with those changes to make it available for all users!

## Adding another criterion

Criteria are pluggable.
Each criterion measures every `K`'s mapping, writes its metrics to `k_<kkk>/analysis/`, and contributes columns to `k_comparison.csv`; its score per `K` is the harmonic mean of those columns.
The framework learns about it from one **registry**, [`src/spatialaim/analysis/registry.py`](../src/spatialaim/analysis/registry.py).

Adding a criterion takes these steps:

**1. Write `src/spatialaim/analysis/<name>.py`** with a subclass of `Criterion` ([`src/spatialaim/analysis/criterion.py`](../src/spatialaim/analysis/criterion.py)):

```python
from .criterion import Criterion, finite

class MyCriterion(Criterion):
    key = "mine"                          # name in the score table and k_selection.json
    label = "My criterion"                # card title in the GUI
    short = "Mine"                        # short label in the GUI's scatter titles
    unit = "what it measures"             # y-axis title in the GUI
    filename = "my_metrics.json"          # written to each k_<kkk>/analysis/
    columns = ("mine_a", "mine_b")        # k_comparison.csv columns combined into the score
    curve_labels = ("variant a", "variant b")

    def analyse(self, adata_sc, adata_st, start_cluster_to_state) -> dict:
        ...                               # this K's metrics, as a JSON-serialisable dict
        return {"a": value_a, "b": value_b}

    def collect(self, data_dir) -> dict[str, float]:
        metrics = self.load(data_dir)     # the dict analyse returned, read back from disk
        return {"mine_a": finite(metrics.get("a")), "mine_b": finite(metrics.get("b"))}
```

|                | Contract                                                                                                                                                                                                                         |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`analyse`**  | gets the current `K`: `adata_st.obsm["mapping_soft"]` (spots × states), `adata_st.obs["mapping_hard"]` (each spot's state), `adata_sc.obs["computed_state"]` (each cell's state) and `start_cluster_to_state`; returns this K's metrics |
| **`collect`**  | returns at least every name in `columns`; optionally `<column>_null` as that column's chance level, and further columns that are only reported                                                                                  |
| **`columns`**  | higher is better and ≥ 0, ideally on a 0–1 scale like the other criteria (a negative value makes the score NaN); names must not clash with existing `k_comparison.csv` columns                                                  |

**2. Register it**

Add an instance to `REGISTRY` ([`src/spatialaim/analysis/registry.py`](../src/spatialaim/analysis/registry.py)):

```python
for c in (Reconstruction(), SpatialOrganisation(), Coherence(), ShapeConsistency(), MyCriterion())
```

It is then computed for every `K` of every run and reported in `k_comparison.csv`.

**3. Optionally let it select `K`**

Add its key to `SELECTION_CRITERIA` in the same file. It then counts towards the best `K`:

- `k_selection.json` (in `single`, `all` and `combinations`)
- `spatialaim gui` (its own plot in the "Choose K" card, its best `K`, the best `K` on all criteria, the Pareto-optimal `K`s and the criterion trade-off scatters)

Removing a key from `SELECTION_CRITERIA` takes the criterion out of all of these again.

**4. Create PR**

Create a PR with those changes to make it available for all users!
