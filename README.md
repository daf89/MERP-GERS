# MERP–GERS

**Multidimensional assessment and visualization of feature-level SHAP explanation reliability**

MERP constructs a feature-level reliability signature from complementary properties of SHAP explanations. GERS visualizes these properties jointly rather than reducing them to a single score. This repository accompanies the ICEEMSIS 2026 MERP–GERS manuscript and contains the experimental notebooks, data snapshots, configurations, models and generated results for two tabular binary-classification case studies.

## Experimental scope

| Dataset | Observations | Features | Train / validation / test | Reference model |
|---|---:|---:|---|---|
| Diabetes | 768 | 8 | 460 / 154 / 154 | CatBoost |
| Water Potability | 3,276 | 9 | 1,965 / 655 / 656 | XGBoost |

The experiments use a stratified split (seed 42). The reference models are trained on TRAIN; explanations and reliability measurements are evaluated on VAL. TEST is reserved and is not used for the reported reliability metrics. The notebooks use native TreeSHAP contributions from CatBoost and XGBoost on the raw model-output scale.

## Reliability dimensions

| Symbol | Property | Operational meaning |
|---|---|---|
| I | Importance | Mean absolute SHAP contribution across validation observations; contextualizes feature influence. |
| R | Robustness | Resistance of the feature's SHAP contributions to one-feature-at-a-time input perturbations. |
| S | Stability | Reproducibility of feature contributions across five stratified bootstrap retrainings. |
| A | Intervention agreement | Spearman rank correlation between absolute SHAP contributions and absolute changes in raw model output after replacing the feature with its TRAIN-derived reference value. |
| SD_R, SD_S | Marginal dispersions | Sample standard deviations of the observation-level robustness and stability scores. |
| C | Robustness coverage | Fraction of validation observations for which a robustness score is available. |

The main perturbation level is 3% of the TRAIN interquartile range (IQR), with sensitivity analyses at 1% and 5% and 30 repetitions per level. Diabetes uses discrete or bounded continuous perturbations and aggregates effective changes; Water preserves missing inputs and evaluates observed values of the perturbed feature. The stability protocol fixes the reference tree counts (72 for Diabetes and 407 for Water) across five bootstrap models. Intervention reference values are learned from TRAIN; the Diabetes protocol uses positive TRAIN medians for the five designated sentinel features. Full details are recorded in the per-step JSON configuration files.

In GERS, the horizontal axis is R, the vertical axis is S, bubble area encodes I (normalized within each dataset), and color encodes A on a common [-1, 1] scale. Envelopes encode marginal dispersions, not confidence intervals or joint covariance. No explanatory profiles or composite scores are used.

## Repository structure

```text
MERP-GERS/
├── README.md
├── requirements.txt
├── .gitignore
├── CITATION.cff
├── DATA_SOURCES.md
├── diabete/
│   ├── diabete.ipynb
│   ├── data/raw/diabetes.csv
│   ├── models/
│   └── results/
│       ├── 01_data_and_reference_model/
│       ├── 02_merp_metrics/
│       ├── 03_multidimensional_analysis/
│       └── 04_gers_visualization/
└── water/
    ├── water.ipynb
    ├── data/raw/water_potability.csv
    ├── data/processed/
    ├── models/
    └── results/
        ├── 01_data_and_reference_model/
        ├── 02_merp_metrics/
        ├── 03_multidimensional_analysis/
        └── 04_gers_visualization/
```

## Reproduce the experiments

The recorded Python version is **3.13.9**. The supplied [requirements.txt](requirements.txt) pins the recorded core package versions; SciPy and the notebook tooling are included without exact pins because their versions were not established in the environment records used here. A clean-environment rerun has not yet been independently verified.

From a fresh clone, create a virtual environment with Python 3.13 and install the dependencies (Windows PowerShell example):

```powershell
git clone https://github.com/daf89/MERP-GERS.git
cd MERP-GERS
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS/Linux, use `python3.13 -m venv .venv` and `source .venv/bin/activate` instead.

Run each notebook separately from its own experiment directory; the notebooks use relative paths rooted in their working directory:

```powershell
cd diabete
python -m jupyter lab
```

Open `diabete.ipynb`, select the environment kernel and execute the substantive code cells in order. Plotly is preinstalled by the requirements file; the existing notebook's standalone `%pip install plotly` cell can be skipped. Stop JupyterLab, return to the repository root and then run:

```powershell
cd ..
cd water
python -m jupyter lab
```

Open `water.ipynb` and run its code cells in order. Each notebook implements the same four steps:

1. **Data and reference model:** audit inputs, perform the stratified partition, fit or reload the reference model, and record predictive performance.
2. **MERP metrics:** calculate I, R, S and A, retaining configuration files and observation-level results.
3. **Multidimensional analysis:** assemble feature signatures, rankings, Spearman correlations and protocol-sensitivity analyses.
4. **GERS visualization:** create static figures and standalone interactive English HTML.

Run in a fresh copy or preserve the published outputs before re-execution: the notebooks write into their experiment's `results/` and `models/` directories, and Water also writes processed splits. Compare regenerated results with the committed CSV and JSON files rather than assuming bitwise equivalence across platforms.

## Published results

| Artifact | Diabetes | Water Potability |
|---|---|---|
| Notebook | [diabete.ipynb](diabete/diabete.ipynb) | [water.ipynb](water/water.ipynb) |
| Validation performance | [CSV](diabete/results/01_data_and_reference_model/predictive_performance.csv) | [CSV](water/results/01_data_and_reference_model/predictive_performance.csv) |
| MERP signatures | [CSV](diabete/results/03_multidimensional_analysis/merp_signature.csv) | [CSV](water/results/03_multidimensional_analysis/merp_signature.csv) |
| Spearman correlations | [CSV](diabete/results/03_multidimensional_analysis/spearman_correlation_matrix.csv) | [CSV](water/results/03_multidimensional_analysis/spearman_correlation_matrix.csv) |
| Correlation figures | [PNG](diabete/results/03_multidimensional_analysis/correlation_matrix.png) | [PNG](water/results/03_multidimensional_analysis/correlation_matrix.png) |
| Agreement sensitivity | [CSV](diabete/results/03_multidimensional_analysis/agreement_sensitivity.csv) | [CSV](water/results/03_multidimensional_analysis/agreement_sensitivity.csv) |
| Static GERS | [PNG](diabete/results/04_gers_visualization/GERS_Diabetes.png) | [PNG](water/results/04_gers_visualization/GERS_Water.png) |
| Interactive GERS | [HTML](diabete/results/04_gers_visualization/GERS_Diabetes_Interactive_EN.html) | [HTML](water/results/04_gers_visualization/GERS_Water_Interactive_EN.html) |

Download the HTML files and open them locally in a web browser to use the interactive features. The standalone HTML embeds its visualization dependencies and requires no internet connection or live LLM service.

### Selected numerical checks

| Quantity | Diabetes | Water Potability |
|---|---:|---:|
| Validation accuracy | 0.8701 | 0.6580 |
| Validation ROC-AUC | 0.9422 | 0.6778 |
| Spearman I–S | 0.6429 | 0.9833 |
| Spearman I–A | -0.3095 | -0.3500 |
| Spearman R–A | 0.4762 | -0.4667 |

These are descriptive results from the committed experimental snapshots, not independent evidence of model reliability, causal feature effects or clinical suitability. In particular, I is shared in the mathematical construction of R and S, so statistical associations should not be interpreted as evidence of independent dimensions. The comparatively low intervention agreement of Sulfate and Insulin illustrates why importance alone does not establish explanation reliability.

The interactive explanations and suggested investigations were prepared in advance with LLM assistance using computed results and metric definitions; they are exploratory, are not dynamically generated, and have not been independently validated through literature or user studies.

## Citation, provenance and licensing

Use [CITATION.cff](CITATION.cff) to cite the repository snapshot. Its project-level attribution is provisional until the final author list and bibliographic details are confirmed; no DOI or publication status is asserted. Cite the specific Git commit used for reproducibility.

See [DATA_SOURCES.md](DATA_SOURCES.md) for input paths, recorded checksums and outstanding provenance and licensing checks. Public accessibility does not establish a redistribution license. Code licensing and third-party dataset permissions remain to be confirmed by the maintainers.
