# Reference aligners (Tangram, TACCO, DOT)

The baseline mappers (`nearest_centroid`, `wann`) work right after `pip install spatial-aim`.
To select one of the reference aligners within SpatialAIM, you additionally need `conda` installed on your machine and one conda environment per aligner.
SpatialAIM runs each aligner out-of-process in its own environment via `conda run`.

| Method  | Environment   | Command                                                                                                                                                                              |
| ------- | ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Tangram | `tangram_env` | `conda env create -f https://raw.githubusercontent.com/bionetslab/SpatialAIM-Repository/main/src/spatialaim/reference_aligners/environment_tangram.yml`                                                        |
| TACCO   | `tacco_env`   | `conda env create -f https://raw.githubusercontent.com/bionetslab/SpatialAIM-Repository/main/src/spatialaim/reference_aligners/environment_tacco.yml`                                                          |
| DOT     | `dot_env`     | `conda env create -f https://raw.githubusercontent.com/bionetslab/SpatialAIM-Repository/main/src/spatialaim/reference_aligners/environment_dot.yml` then `Rscript -e "remotes::install_github('saezlab/DOT')"` |

The env `.yml` files live in [`src/spatialaim/reference_aligners/`](../src/spatialaim/reference_aligners).

> For SpatialAIM to use the environments, please make sure SpatialAIM can find your conda executable.
> Either set the environment variable `CONDA_EXE` or add your path to your conda installation to `PATH`.
> Make sure `exe = os.environ.get("CONDA_EXE") or shutil.which("conda")` returns the path to your conda.

To add another aligner, see [Adding another reference aligner](development.md#adding-another-reference-aligner).
