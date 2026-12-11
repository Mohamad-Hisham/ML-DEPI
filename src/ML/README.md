# Machine Learning — concept notebooks

Each notebook gathers everything from the ML sessions, materials, assignments and projects on one topic. All of them have been executed end to end.

| Notebook | Built from |
|---|---|
| `01_Linear_Regression_and_Gradient_Descent.ipynb` | Session-1 Quiz, Session-2 slides / code / `GUI.py` / `Task.pdf` assignment (solved), normal equation |
| `02_Multiple_Polynomial_Regression_and_Regularization.ipynb` | Session-3 (multiple and polynomial regression, p-values, metrics, Ridge / Lasso), Session-4 (PolynomialFeatures, over/underfitting, bias–variance, mind map), Session-6 interview questions (answered) |
| `03_Logistic_Regression.ipynb` | Session-5 slides and notebook, Session-6 Social Network Ads code (bugs fixed) |
| `04_Support_Vector_Machines.ipynb` | Session-7 slides, `SVM-THEORY.IPYNB` (full derivation), `SVM.ipynb` (customer purchases and wine; fixes noted) |
| `05_Decision_Trees_and_Ensembles.ipynb` | Session-8 slides, `DT.ipynb`, `code.ipynb` (PlayTennis), ID3 from scratch, pruning and ensembles |
| `06_Project1_Model_Evaluation_Boston_Housing.ipynb` | Project-1, with every question answered and the client-data bug fixed |
| `07_Project2_Supervised_Learning_Finding_Donors.ipynb` | Project-2, with every question answered and an improved model |

Corrections to slides or class code appear in the notebooks as quoted notes ("Correction", "Bug fix").

## Folder layout

| Folder | Contents | Used by |
|---|---|---|
| `data/` | `Salary_Data.csv` | 01, 02, 05 |
| | `Social_Network_Ads.csv` | 03, 05 |
| | `customer_purchases.csv` | 04 |
| | `PlayTennis.csv` | 05 |
| | `housing.csv` | 06 |
| | `census.csv` | 07 |
| `images/` | `dt-recap.png` | 05 |
| `helpers/project1/` | `visuals.py` (Project-1 plotting helpers) | 06 |
| `helpers/project2/` | `visuals.py` (Project-2 plotting helpers) | 07 |

Paths are relative, so run the notebooks from this folder (Jupyter and VS Code do this by default). The wine dataset in 04 and the bias–variance data in 02 come from scikit-learn or are generated in code, so they need no file.

The original `Session-*` and `Project-*` folders (slides, class notebooks, assignment PDFs) were removed to keep the repo lean. Everything in them is covered by the notebooks, and the files are still in git history (for example commit `1afe902`): `git show 1afe902:"src/ML/Session-7/materials/SVM.pdf" > SVM.pdf`.
