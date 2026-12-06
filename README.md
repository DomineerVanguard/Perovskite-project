# Perovskite Solar Cell Datasets and Models

## Merged datasets

| Workbook | Device records | Fields |
| --- | ---: | ---: |
| [Perovskite Database](datasets/perovskite_database_external_merged_source.xlsx) | 67,399 | 410 |
| [SAM Database](datasets/sam_database_merged.xlsx) | 4,244 | 26 |

The workbooks retain the merged device records and their literature references where available. The SAM workbook contains the merged `Sheet1` table.

## Model notebooks

- The full-database workflow covers power conversion efficiency (PCE) classification and regression, open-circuit voltage, short-circuit current density, fill factor, SHAP, temperature partial dependence, and device screening. [Full-database notebook](scripts/full_database_pipeline_notebook.ipynb)
- QuadReg-SAM fits the random forest, ExtraTrees, XGBoost, and CatBoost ensemble and screens SAM candidates under measured-support constraints. [QuadReg-SAM notebook](scripts/sam_subset_pipeline_notebook.ipynb)

## Run the notebooks

Create a Python 3.10 environment with the modeling dependencies. Run each notebook in order using the `pvpython` kernel.

```bash
uv venv --python 3.10
source .venv/bin/activate
uv pip install -r requirements.txt jupyterlab ipykernel
python -m ipykernel install --user --name pvpython --display-name pvpython
jupyter lab
```

QuadReg-SAM reads the included SAM workbook and writes fitted models and screening output under `results/sam_output/`.

To run the full-database notebook, set `PSC_TRAINING_WORKBOOK` to the path of a locally prepared training workbook before starting Jupyter. The feature-building and J–V cells define the required input columns. The workflow writes its output under `results/notebook_out/`.
