# Dataset Provenance and Licensing

This document presents the origin, characteristics, reference
distributions, licensing information, and experimental handling
of the two datasets used in the MERP–GERS framework.

The reference distributions and the actual experimental
snapshots are distinguished to ensure scientific transparency,
traceability, and reproducibility.

## 1. Diabetes Dataset

### General Information

- Dataset name: Pima Indians Diabetes Database
- Original institution: National Institute of Diabetes and
  Digestive and Kidney Diseases (NIDDK), USA
- Dataset donor: Vincent Sigillito
- Original scientific publication: 1988
- UCI repository reception date: May 9, 1990
- Reference distribution platform: Kaggle
- Reference publisher: UCI Machine Learning
- Reference dataset version: 1
- Reference distribution update: October 6, 2016
- Reference dataset URL:
  https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database
- Alternative reference URL:
  https://www.openml.org/d/37
- Reported reference license: CC0 1.0 Universal (Public Domain)
- License URL:
  https://creativecommons.org/publicdomain/zero/1.0/
- File format: CSV
- Experimental file: diabete/data/raw/diabetes.csv
- Application domain: Healthcare
- Machine learning task: Binary classification

### Dataset Characteristics

- Number of observations: 768
- Number of input features: 8
- Number of classes: 2
- Target variable: Outcome
- Training observations: 460
- Validation observations: 154
- Test observations: 154
- Reference model: CatBoost

The eight input features are:

1. Pregnancies
2. Glucose
3. BloodPressure
4. SkinThickness
5. Insulin
6. BMI
7. DiabetesPedigreeFunction
8. Age

The dataset is used for the experimental evaluation of
feature-level SHAP explanation properties in a healthcare-
related binary classification task.

### Data Handling and Provenance

The experimental snapshot contains no explicit missing values
and no zero-coded values in the five designated sentinel
features: Glucose, BloodPressure, SkinThickness, Insulin,
and BMI.

No additional preprocessing of the supplied input snapshot
was applied before the reference model training.

However, the absence of zero-coded sentinel values differs
from the original Pima Indians Diabetes dataset. Therefore,
preprocessing potentially performed before obtaining the
experimental snapshot has not been established.

The intervention agreement protocol uses positive TRAIN
medians for the five designated sentinel features.

The reference Kaggle distribution reports a CC0 license.
The exact upstream distribution, preprocessing history,
and redistribution permissions for the experimental
snapshot remain to be confirmed.

### Original Scientific Reference

Smith, J. W., Everhart, J. E., Dickson, W. C.,
Knowler, W. C., & Johannes, R. S. (1988).

Using the ADAP learning algorithm to forecast the onset
of diabetes mellitus.

Proceedings of the Symposium on Computer Applications
and Medical Care, pp. 261–265.

Publication URL:
https://pmc.ncbi.nlm.nih.gov/articles/PMC2245318/

---

## 2. Water Potability Dataset

### General Information

- Dataset name: Water Quality
- Alternative name: Water Potability
- Dataset publisher: Aditya Kadiwal
- Original data collection institution: Not established
- Original data collection date: Not established
- Reference distribution platform: Kaggle
- Reference dataset version: 3
- Reference version date: April 25, 2021
- Reference dataset URL:
  https://www.kaggle.com/datasets/adityakadiwal/water-potability
- Reported reference license: CC0 1.0 Universal (Public Domain)
- License URL:
  https://creativecommons.org/publicdomain/zero/1.0/
- File format: CSV
- Experimental file: water/data/raw/water_potability.csv
- Application domain: Water quality and public health
- Machine learning task: Binary classification

### Dataset Characteristics

- Number of observations: 3276
- Number of input features: 9
- Number of classes: 2
- Target variable: Potability
- Training observations: 1965
- Validation observations: 655
- Test observations: 656
- Reference model: XGBoost
- Number of missing entries: 1434

The nine input features are:

1. ph
2. Hardness
3. Solids
4. Chloramines
5. Sulfate
6. Conductivity
7. Organic_carbon
8. Trihalomethanes
9. Turbidity

The dataset contains physicochemical measurements used
to classify water samples according to their potability
labels.

### Data Handling and Provenance

The experimental dataset contains 1434 missing entries.

No imputation or removal of missing values was performed
before reference model training. Missing values are handled
through the native missing-value mechanism of XGBoost.

Robustness is evaluated on observed values of the perturbed
feature, while the intervention agreement protocol can
replace missing entries using TRAIN-derived reference values.

The derived training, validation, and test datasets are
available in the water/data/processed/ directory.

The experimental snapshot is consistent with the structure
of the reference Kaggle distribution. The exact downloaded
version and its file identity have not been independently
confirmed.

The reference Kaggle distribution reports a CC0 license.
Its applicability to the experimental snapshot and derived
artifacts remains to be confirmed.

### Dataset Reference

Kadiwal, A. (2021). Water Quality [Data set]. Kaggle.

https://www.kaggle.com/datasets/adityakadiwal/water-potability

---

## 3. Experimental Dataset Summary

| Property | Diabetes | Water Potability |
|---|---|---|
| Observations | 768 | 3276 |
| Input features | 8 | 9 |
| Target | Outcome | Potability |
| Training | 460 | 1965 |
| Validation | 154 | 655 |
| Test | 154 | 656 |
| Reference model | CatBoost | XGBoost |
| Missing entries | 0 | 1434 |
| Reference distribution | Kaggle | Kaggle |
| Reported reference license | CC0 1.0 | CC0 1.0 |

Both experiments use a stratified partitioning protocol
with a fixed random seed of 42.

The TRAIN partition is used for model training and
reference-value estimation.

The VALIDATION partition is used to evaluate predictive
performance and the multidimensional MERP properties.

The TEST partition is reserved and is not used for the
reported MERP reliability measurements.

---

## 4. Dataset Integrity and Reproducibility

The SHA-256 checksums identify the input snapshots used
for the reported experimental results.

| Input snapshot | Shape (rows × columns, including target) | Target | Recorded SHA-256 |
|---|---|---|---|
| [Diabetes](diabete/data/raw/diabetes.csv) | 768 × 9 | Outcome | `e25ebf48cce3c03cacbbdd007e356ad0a2f7818747cf471f79371f9753869697` |
| [Water Potability](water/data/raw/water_potability.csv) | 3276 × 10 | Potability | `904004bde729bfe3d2e195f46343bceead09e32a0eb95bb8184e7e20e029b2bf` |

These checksums are recorded in the committed dataset
summary files:

- [Diabetes dataset summary](diabete/results/01_data_and_reference_model/dataset_summary.json)
- [Water dataset summary](water/results/01_data_and_reference_model/dataset_summary.json)

The checksums can be verified locally using:

Windows PowerShell:

    Get-FileHash diabete/data/raw/diabetes.csv -Algorithm SHA256

    Get-FileHash water/data/raw/water_potability.csv -Algorithm SHA256

Linux:

    sha256sum diabete/data/raw/diabetes.csv

    sha256sum water/data/raw/water_potability.csv

The checksums establish the identity of the experimental
snapshots when the computed values match the recorded
values. They do not establish upstream provenance or
redistribution rights.

Both experiments retain their dataset audits, split
assignments, model configurations, software environments,
and summary statistics in their respective
01_data_and_reference_model directories.

---

## 5. Licensing and Attribution

The reference distributions of the Diabetes and Water
Potability datasets report the Creative Commons CC0 1.0
Universal public domain dedication.

CC0 license documentation:

https://creativecommons.org/publicdomain/zero/1.0/

The exact upstream source, version, preprocessing history,
and redistribution permissions of the experimental
snapshots must be confirmed separately.

The software license associated with MERP–GERS is distinct
from the licenses applicable to third-party datasets.
Any software license adopted for this repository does not
automatically extend to third-party input data.

The original dataset creators and distributors should be
acknowledged in scientific publications and derivative
research, even when attribution is not required by the
applicable dataset license.

If redistribution permissions cannot be established,
the maintainers should provide instructions for obtaining
authorized dataset copies instead of distributing the
affected files and address previously published Git
history as appropriate.

---

## 6. Reference Metadata Verification

Reference dataset metadata reviewed on December 25, 2026.

This date refers to the verification of reference dataset
information and does not represent the original dataset
download date or data collection date.

Additional metadata references:

Diabetes historical dataset documentation:
https://www.openml.org/d/37

Archived Kaggle Diabetes distribution metadata:
https://github.com/estepi/kaggle/blob/master/pima-indians-diabetes-database

Water Quality distribution metadata:
https://nichedb.dev/i/752354758

Creative Commons CC0 documentation:
https://creativecommons.org/publicdomain/zero/1.0/