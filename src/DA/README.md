# Data Analysis — concept notebooks

| Notebook | Topic |
|---|---|
| `01_NumPy_and_Linear_Algebra.ipynb` | Linear algebra (vectors, matrices, tensors) and NumPy, plus tasks |
| `02_Pandas.ipynb` | Series, DataFrames, selection, missing data, groupby, merge and pivot |
| `03_Data_Preprocessing.ipynb` | The 15-step preprocessing checklist (Titanic), outliers, scaling, encoding, Session-3 project and insurance assignment, plus the `src/Research/` outlier article and its Medium writing template |
| `04_Data_Visualization.ipynb` | Matplotlib, Seaborn and Plotly (needs `pip install plotly nbformat`) |
| `05_Final_Project_FordGoBike_EDA_SQL_Dashboard.ipynb` | Final project: star-schema SQL, EDA questions, dashboard |

## Folder layout

| Folder | Contents | Used by |
|---|---|---|
| `data/` | `file.npz` (saved NumPy arrays) | 01 |
| | `Titanic.csv` | 03, 04 |
| | `insurance.csv` (Session-5 assignment) | 03, 04 |
| | `fordgobike-tripdataFor201902.csv` (≈ 29 MB) | 05 |
| | `Dash.csv` (dashboard demo data) | 05 |
| `images/` | `Outiler-Boxplot.webp` | 03 |
| `helpers/preprocessing_project/` | The Session-3 assignment project: `config/` package, `preprocessing.py` and its own `data/Titanic.csv` (its `config.py` points there) | 03 |

Paths are relative, so run the notebooks from this folder (Jupyter and VS Code do this by default). `02_Pandas.ipynb` builds its small tables in code and needs no file.

The original `Session-*` and `Final project` folders were removed to keep the repo lean. Everything in them is covered by the notebooks, and the files are still in git history (for example commit `1afe902`): `git show 1afe902:"src/DA/Session-3/material/Session 3_Data_Pre-processing.pdf" > slides.pdf`.
