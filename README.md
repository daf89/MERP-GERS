# MERP–GERS

## Multidimensional Assessment and Visualization of Feature-Level SHAP Explanation Reliability

MERP–GERS is a framework designed to assess and visualize
the reliability of SHAP explanations at the feature level
in tabular machine learning.

MERP constructs a multidimensional reliability signature
from complementary explanatory properties, while GERS
provides an integrated visual representation of these
properties without reducing them to a single composite score.

This repository accompanies the ICEEMSIS 2026 MERP–GERS
scientific manuscript and provides the experimental
notebooks, datasets, trained models, configurations,
quantitative results, and interactive visualizations
required to support scientific transparency and
experimental reproducibility.

---

## 1. Research Objectives

The MERP–GERS framework aims to:

- Assess SHAP explanations at the feature level.
- Distinguish feature importance from explanation reliability.
- Evaluate complementary explanatory properties.
- Identify contrasts between reliability dimensions.
- Investigate relationships between explanation metrics.
- Analyze sensitivity to experimental protocol choices.
- Provide integrated and interactive visualizations.
- Support exploratory, feature-specific investigations.

---

## 2. Experimental Case Studies

Two tabular binary classification datasets are used to
evaluate the proposed framework in distinct application
domains.

| Dataset | Observations | Features | Training | Validation | Test | Reference Model |
|---|---:|---:|---:|---:|---:|---|
| Diabetes | 768 | 8 | 460 | 154 | 154 | CatBoost |
| Water Potability | 3276 | 9 | 1965 | 655 | 656 | XGBoost |

Both experiments use stratified data partitioning with
a fixed random seed of 42.

Reference models are trained using the TRAIN partition.
SHAP explanations and MERP reliability measurements
are evaluated using the VALIDATION partition.

The TEST partition is reserved and is not used in the
reported reliability measurements.

Native TreeSHAP contributions from CatBoost and XGBoost
are computed on the raw model-output scale.

### Dataset Sources

| Dataset | Reference Distribution | Reported Reference License |
|---|---|---|
| Pima Indians Diabetes Database | [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) | CC0 1.0 |
| Water Potability | [Kaggle](https://www.kaggle.com/datasets/adityakadiwal/water-potability) | CC0 1.0 |

Detailed information concerning dataset provenance,
reference publications, licensing, data handling,
and recorded SHA-256 checksums is provided in:

[DATA_SOURCES.md](DATA_SOURCES.md)

The reported reference licenses must be distinguished
from the redistribution permissions applicable to the
exact experimental snapshots.

---

## 3. MERP Reliability Dimensions

MERP characterizes every feature through four
complementary explanatory properties.

| Symbol | Dimension | Description |
|---|---|---|
| I | Importance | Mean absolute SHAP contribution across validation observations. |
| R | Robustness | Resistance of SHAP contributions to controlled input perturbations. |
| S | Stability | Reproducibility of SHAP contributions across bootstrap model retraining. |
| A | Intervention Agreement | Spearman correlation between absolute SHAP contributions and absolute intervention-induced model-output changes. |

Three additional indicators complement these dimensions.

| Symbol | Indicator | Description |
|---|---|---|
| SD_R | Robustness Dispersion | Sample standard deviation of observation-level robustness scores. |
| SD_S | Stability Dispersion | Sample standard deviation of observation-level stability scores. |
| C | Robustness Coverage | Proportion of validation observations with an available robustness score. |

Importance is treated as a contextual measure of feature
influence rather than a direct indicator of explanation
reliability.

### 3.1 Robustness Protocol

Robustness evaluates the sensitivity of SHAP contributions
to controlled, feature-specific perturbations.

The main perturbation intensity is 3% of the TRAIN
interquartile range (IQR).

Sensitivity analyses are also performed at 1% and 5%,
with 30 repetitions per perturbation level.

The Diabetes experiment uses effective discrete or
bounded continuous perturbations, while the Water
experiment preserves missing values and evaluates
robustness on observed feature values.

### 3.2 Stability Protocol

Stability evaluates the reproducibility of feature
attributions across five models retrained using
stratified bootstrap samples of TRAIN.

The number of trees is fixed across bootstrap models:

- Diabetes: 72 trees using CatBoost.
- Water Potability: 407 trees using XGBoost.

The VALIDATION partition remains fixed during stability
evaluation.

### 3.3 Intervention Agreement Protocol

Intervention agreement measures the correspondence
between absolute SHAP contributions and absolute
changes in raw model output following feature replacement.

The intervention reference values are estimated from
TRAIN.

For Diabetes, positive TRAIN medians are used for the
five designated sentinel features.

For Water Potability, observed TRAIN medians are used
as the main intervention reference.

Alternative intervention references are investigated
through sensitivity analysis.

Intervention agreement is an exploratory measure of
model-output correspondence and does not establish
causal feature effects.

---

## 4. GERS Visualization

GERS provides a multidimensional representation that
combines the four MERP properties and their dispersions.

| Visual Component | Represented Property |
|---|---|
| Horizontal axis | Robustness (R) |
| Vertical axis | Stability (S) |
| Bubble area | Importance (I) |
| Bubble color | Intervention Agreement (A) |
| Dispersion envelope | Marginal variability of R and S |

Bubble areas are normalized within each dataset.

The intervention agreement color scale is shared
across both experiments and ranges from -1 to 1.

Dispersion envelopes represent marginal standard
deviations rather than confidence intervals or
joint covariance structures.

GERS does not assign predefined explanatory profiles
or calculate a composite reliability score.

### Water Potability

![Water Potability GERS](water/results/04_gers_visualization/GERS_Water.png)

### Diabetes

![Diabetes GERS](diabete/results/04_gers_visualization/GERS_Diabetes.png)

---

## 5. Repository Structure

```text
MERP-GERS/
├── README.md
├── requirements.txt
├── LICENSE
├── CITATION.cff
├── DATA_SOURCES.md
├── .gitignore
│
├── diabete/
│   ├── diabete.ipynb
│   ├── data/
│   │   └── raw/
│   │       └── diabetes.csv
│   ├── models/
│   └── results/
│       ├── 01_data_and_reference_model/
│       ├── 02_merp_metrics/
│       ├── 03_multidimensional_analysis/
│       └── 04_gers_visualization/
│
└── water/
    ├── water.ipynb
    ├── data/
    │   ├── raw/
    │   │   └── water_potability.csv
    │   └── processed/
    ├── models/
    └── results/
        ├── 01_data_and_reference_model/
        ├── 02_merp_metrics/
        ├── 03_multidimensional_analysis/
        └── 04_gers_visualization/
```

---

## 6. Experimental Workflow

Both experimental notebooks implement the same four
main methodological steps.

### Step 01 — Data and Reference Model

- Dataset loading and auditing.
- Stratified data partitioning.
- Reference model training.
- Predictive performance evaluation.
- Export of data and model configurations.

### Step 02 — MERP Metrics

- SHAP attribution computation.
- Feature importance evaluation.
- Explanation robustness evaluation.
- Explanation stability evaluation.
- Intervention agreement evaluation.

### Step 03 — Multidimensional Analysis

- MERP signature construction.
- Feature rankings and metric contrasts.
- Spearman correlation analysis.
- Robustness sensitivity analysis.
- Intervention agreement sensitivity analysis.

### Step 04 — GERS Visualization

- Static multidimensional GERS visualization.
- Interactive feature-level visualization.
- Selectable dispersion envelopes.
- Exploratory explanatory interpretations.
- Suggested investigation paths.
- Export of selected feature diagnostics.

---

## 7. Experimental Environment

The recorded experimental Python version is 3.13.9.

The following versions of the directly required libraries
have been recorded in the experimental environment or
reported during the environment verification.

| Package | Version |
|---|---|
| Python | 3.13.9 |
| NumPy | 2.3.5 |
| pandas | 2.3.3 |
| SciPy | 1.16.3 |
| scikit-learn | 1.7.2 |
| CatBoost | 1.2.10 |
| XGBoost | 3.3.0 |
| Matplotlib | 3.10.6 |
| Plotly | 6.3.0 |
| IPython | 9.7.0 |
| ipykernel | 6.31.0 |
| JupyterLab | 4.4.7 |

The direct dependencies are specified with exact versions
in the following file:

[requirements.txt](requirements.txt)

These specifications support experimental reproducibility.
A complete independent re-execution of both notebooks
in a newly installed Python environment remains to be
verified.

---

## 8. Installation and Reproduction

### 8.1 Clone the Repository

```bash
git clone https://github.com/daf89/MERP-GERS.git
cd MERP-GERS
```

### 8.2 Create a Python Virtual Environment

On Windows:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
python3.13 -m venv .venv
source .venv/bin/activate
```

### 8.3 Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 8.4 Execute the Diabetes Experiment

From the repository root:

```bash
cd diabete
python -m jupyter lab
```

Open the following notebook:

```text
diabete.ipynb
```

Select the Python kernel associated with the virtual
environment and execute the experimental cells in order.

The standalone Plotly installation cell can be skipped
because Plotly is already included in requirements.txt.

### 8.5 Execute the Water Potability Experiment

Stop the previous JupyterLab session.

From the diabete directory, execute:

```bash
cd ..
cd water
python -m jupyter lab
```

Open the following notebook:

```text
water.ipynb
```

Execute the experimental cells in their original order.

Both notebooks use relative file paths and should be
executed from their respective experiment directories.

### 8.6 Reproducibility Verification

The notebooks regenerate experimental models,
quantitative results, configurations, and visualizations.

A fresh repository copy should be used when reproducing
the experiments to avoid overwriting the published
reference outputs.

Regenerated results should be compared with the committed
CSV and JSON files.

Minor numerical differences may occur across operating
systems, hardware configurations, or computational
environments.

---

## 9. Published Experimental Results

| Experimental Resource | Diabetes | Water Potability |
|---|---|---|
| Jupyter Notebook | [Notebook](diabete/diabete.ipynb) | [Notebook](water/water.ipynb) |
| Predictive Performance | [CSV](diabete/results/01_data_and_reference_model/predictive_performance.csv) | [CSV](water/results/01_data_and_reference_model/predictive_performance.csv) |
| MERP Signatures | [CSV](diabete/results/03_multidimensional_analysis/merp_signature.csv) | [CSV](water/results/03_multidimensional_analysis/merp_signature.csv) |
| Feature Rankings | [CSV](diabete/results/03_multidimensional_analysis/feature_rankings.csv) | [CSV](water/results/03_multidimensional_analysis/feature_rankings.csv) |
| Spearman Correlations | [CSV](diabete/results/03_multidimensional_analysis/spearman_correlation_matrix.csv) | [CSV](water/results/03_multidimensional_analysis/spearman_correlation_matrix.csv) |
| Correlation Visualization | [PNG](diabete/results/03_multidimensional_analysis/correlation_matrix.png) | [PNG](water/results/03_multidimensional_analysis/correlation_matrix.png) |
| Robustness Sensitivity | [CSV](diabete/results/03_multidimensional_analysis/robustness_sensitivity.csv) | [CSV](water/results/03_multidimensional_analysis/robustness_sensitivity.csv) |
| Agreement Sensitivity | [CSV](diabete/results/03_multidimensional_analysis/agreement_sensitivity.csv) | [CSV](water/results/03_multidimensional_analysis/agreement_sensitivity.csv) |
| Static GERS | [PNG](diabete/results/04_gers_visualization/GERS_Diabetes.png) | [PNG](water/results/04_gers_visualization/GERS_Water.png) |
| Interactive GERS (online) | [Launch Diabetes](https://daf89.github.io/MERP-GERS/diabete/results/04_gers_visualization/GERS_Diabetes_Interactive_EN.html) | [Launch Water Potability](https://daf89.github.io/MERP-GERS/water/results/04_gers_visualization/GERS_Water_Interactive_EN.html) |
| Standalone HTML file | [View/download HTML](diabete/results/04_gers_visualization/GERS_Diabetes_Interactive_EN.html) | [View/download HTML](water/results/04_gers_visualization/GERS_Water_Interactive_EN.html) |

### Selected Quantitative Results

| Measure | Diabetes | Water Potability |
|---|---:|---:|
| Validation Accuracy | 0.8701 | 0.6580 |
| Validation F1-score | 0.8148 | 0.4667 |
| Validation ROC-AUC | 0.9422 | 0.6778 |
| Spearman I–S | 0.6429 | 0.9833 |
| Spearman I–A | -0.3095 | -0.3500 |
| Spearman R–A | 0.4762 | -0.4667 |
| Spearman R–SD_R | -0.9762 | -0.8000 |

The experimental results demonstrate that high feature
importance does not necessarily coincide with high
intervention agreement.

Sulfate in the Water Potability experiment and Insulin
in the Diabetes experiment illustrate this contrast.

These observations support the multidimensional
assessment of SHAP explanations rather than the use
of a single importance-based ranking.

---

## 10. Interactive GERS Interfaces

The repository provides two standalone interactive HTML visualizations in English. Both interfaces are publicly accessible via GitHub Pages.

### 10.1 Launch the interactive interfaces online

| Case study | Live interactive visualization |
|---|---|
| Diabetes | [Launch GERS — Diabetes](https://daf89.github.io/MERP-GERS/diabete/results/04_gers_visualization/GERS_Diabetes_Interactive_EN.html) |
| Water Potability | [Launch GERS — Water Potability](https://daf89.github.io/MERP-GERS/water/results/04_gers_visualization/GERS_Water_Interactive_EN.html) |

Open either link directly in a modern web browser. No GitHub account, Python environment, or installation is required.

### 10.2 Download and use offline

| Case study | Standalone HTML source file |
|---|---|
| Diabetes | [GERS_Diabetes_Interactive_EN.html](diabete/results/04_gers_visualization/GERS_Diabetes_Interactive_EN.html) |
| Water Potability | [GERS_Water_Interactive_EN.html](water/results/04_gers_visualization/GERS_Water_Interactive_EN.html) |

To use an interface locally:

1. Open the corresponding source file on GitHub and use the file download control (Download raw file), rather than saving the GitHub webpage.
2. Alternatively, select **Code → Download ZIP** from the [repository home page](https://github.com/daf89/MERP-GERS), extract the archive, and navigate to the `results/04_gers_visualization/` folder of the desired experiment.
3. Open the downloaded `.html` file directly in a web browser.

The standalone HTML files contain their visualization dependencies and are designed for offline use. A network connection is needed to access the GitHub Pages versions, but no active LLM service is required for either mode.

### 10.3 Interface functionality

The interfaces provide:

- Interactive feature selection.
- Feature-level MERP signatures.
- Relative metric rankings.
- Selectable dispersion envelopes.
- Robustness coverage.
- Protocol sensitivity evidence.
- Favorable findings.
- Points requiring attention.
- Indicative interpretations.
- Suggested investigation paths.
- Export of selected feature diagnostics.

The online interfaces visualize the committed experimental outputs; they do not retrain the models or recalculate MERP metrics at runtime.

---

## 11. LLM-Assisted Interpretations

The explanatory interpretations and suggested
investigations were prepared in advance with
LLM assistance using the computed experimental
results and metric definitions.

The LLM does not compute the MERP metrics and is not
called dynamically by the interactive interface.

The generated interpretations are exploratory and
should not be considered independently validated
scientific conclusions or domain-specific recommendations.

Their future improvement may involve traceable literature
grounding, dynamic generation, and evaluation by
domain experts and end users.

---

## 12. Scientific Scope and Limitations

The framework provides a multidimensional assessment
of feature-level SHAP explanation properties under
specified experimental conditions.

The following limitations should be considered:

- Feature importance alone does not establish
  explanation reliability.
- Robustness depends on the perturbation protocol.
- Stability depends on the retraining protocol.
- Intervention agreement depends on the selected
  intervention reference and evaluation population.
- Importance is shared in the mathematical
  construction of robustness and stability.
- Correlation analysis remains descriptive and
  exploratory.
- The number of bootstrap models is limited to five.
- Dispersion envelopes do not represent confidence
  intervals or joint covariance structures.
- Predictive performance does not establish
  explanation reliability or domain validity.
- Causality, clinical suitability, and real-world
  actionability are not established.
- LLM-assisted interpretations have not been
  independently validated by literature or users.

---

## 13. Citation

If you use MERP–GERS in your research, please cite
the repository and identify the specific Git commit
used for the experiment.

Citation metadata is available in:

[CITATION.cff](CITATION.cff)

Repository URL:

https://github.com/daf89/MERP-GERS

Conference:

ICEEMSIS 2026

Authors (as recorded in CITATION.cff):

- Sidi Mohamed Dafali
- Mohamed Kissi
- Omar El Beggar

Affiliation: LIM Laboratory, Faculty of Sciences and Techniques of Mohammedia, Hassan II University of Casablanca, Morocco.

The complete bibliographic reference for the conference paper can be added once the publication details are available.

---

## 14. License

The software developed for the MERP–GERS framework
is distributed under the MIT License.

The full software license is available in:

[LICENSE](LICENSE)

Third-party datasets remain subject to their respective
licensing and redistribution conditions.

Dataset provenance, reference distribution licenses,
and experimental snapshot information are documented in:

[DATA_SOURCES.md](DATA_SOURCES.md)

---

## 15. Contact and Repository Maintenance

For questions regarding the experimental methodology,
reproducibility, implementation, or reported results,
please use the GitHub Issues section:

https://github.com/daf89/MERP-GERS/issues

GitHub repository:

https://github.com/daf89/MERP-GERS
