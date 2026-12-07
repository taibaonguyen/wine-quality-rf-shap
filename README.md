# What Makes a Good Wine? Wine quality with Random Forest and SHAP

Data Visualisation final project. The notebook profiles and cleans the UCI Wine Quality data, predicts whether a wine is *good* (quality ≥ 7) from 11 physicochemical properties with a Random Forest, and explains the model with permutation importance and SHAP.

## Research questions

- **RQ1:** How accurately can wine quality (good vs. average/poor) be predicted from 11 physicochemical properties?
- **RQ2:** Which properties contribute most to the predictions, and in which direction?
- **RQ3:** Do the important properties differ between red and white wines?

## Files

```text
DATA VISUALIZATION REPORT.pdf           Final report (IEEE format)
Wine_Quality_RF_SHAP_Project.ipynb      Analysis and figures
wine+quality/winequality-red.csv        Original dataset (red, 1,599 wines)
wine+quality/winequality-white.csv      Original dataset (white, 4,898 wines)
wine+quality/winequality.names          Original UCI description
requirements.txt                        Python dependencies
wine_quality_outputs/
  figures/                              PNG (300 DPI) and vector PDF
  summary_tables/                       Class balance, correlations, red vs white, key findings
  model_results/                        Split, cross-validation, metrics, predictions, importance, SHAP
  data_quality_reports/                 Profiling and cleaning checks
report/
  main.tex                              IEEE conference paper (IEEEtran, compile on Overleaf)
  figures/                              Figures used in the paper
```

`Wine_Quality_Figures.zip` and `Wine_Quality_IEEE_Report_Overleaf.zip` are generated convenience copies and are excluded from Git. To build the paper, upload the `report/` folder to Overleaf and compile `main.tex`.

## Setup and run

Tested with Python 3.13. Run commands **inside this repository directory**, not its parent folder.

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name wine-rf-shap --display-name "Python (wine-rf-shap)"
```

Open `Wine_Quality_RF_SHAP_Project.ipynb` in VS Code, select `.venv` as the notebook kernel, then choose **Restart Kernel and Run All**.

Alternatively, execute and save the notebook from PowerShell:

```powershell
.\.venv\Scripts\python.exe -m nbconvert --execute --to notebook --inplace Wine_Quality_RF_SHAP_Project.ipynb --ExecutePreprocessor.kernel_name=wine-rf-shap --ExecutePreprocessor.timeout=900
```

Running all cells regenerates the output directory and the figure ZIP (about 1-2 minutes). Numbers may differ slightly across library versions; use the pinned dependencies for comparison.

## Data source

Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009). *Wine Quality* [Dataset]. UCI Machine Learning Repository. <https://doi.org/10.24432/C56S3T>.

The original CSV files are included in `wine+quality/`. If absent, download them from [UCI Wine Quality](https://archive.ics.uci.edu/dataset/186/wine-quality) and place them at those exact paths.

SHA-256 of the verified source files:

```text
4a402cf041b025d4566d954c3b9ba8635a3a8a01e039005d97d6a710278cf05e  winequality-red.csv
76c3f809815c17c07212622f776311faeb31e87610d52c26d87d6e361b169836  winequality-white.csv
```

## Analysis decisions

- One row is one wine sample. The two files are combined and a `wine_type` column is added; it is used only for grouping (RQ3), not as a model feature.
- No missing values. Remove 1,177 exact duplicate rows so the same wine cannot appear in both train and test: 6,497 → 5,320 wines.
- Target: **good = quality ≥ 7** (19.0% of wines), average/poor = quality ≤ 6.
- Stratified 80/20 train/test split by label and wine type (4,256 / 1,064 wines), `random_state = 42`.
- Random Forest: 300 trees, `min_samples_leaf = 2`, `class_weight = "balanced"`. No tuning on the test set; 5-fold cross-validation on train checks stability.
- Baseline: majority class ("always average/poor").
- Explanations on the test set: permutation importance (drop in ROC-AUC, 20 repeats) and SHAP (`TreeExplainer`, probability of "good").
- RQ3: one separate Random Forest per wine type with the same settings and rows.

## Verified test results

| Model | Accuracy | Balanced acc. | Precision | Recall | F1 | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Majority baseline | 0.810 | 0.500 | 0.000 | 0.000 | 0.000 | 0.500 |
| Random Forest | 0.836 | 0.766 | 0.559 | 0.653 | 0.603 | 0.874 |

5-fold CV on train: ROC-AUC 0.849 ± 0.009.

- **RQ1:** The Random Forest ranks good wines well (ROC-AUC 0.87) and finds about two thirds of them; the baseline has high accuracy but finds none.
- **RQ2:** Alcohol is by far the most important property (higher → more likely good), followed by density, volatile acidity and chlorides (higher → less likely good). Sulphates push towards good.
- **RQ3:** Alcohol is first for both types. Red wines then rely on sulphates and volatile acidity; white wines on density and chlorides.

Importance and SHAP show what the model uses — association, not causation. Results cover Portuguese Vinho Verde wines only, and the red-wine estimates rest on few good samples (37 in the red test set).

## Git

Commit the notebook, source data, dependencies, documentation and output snapshot when ready. Keep virtual environments, notebook checkpoints and generated ZIP archives out of version control.
