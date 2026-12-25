# Dataset provenance and licensing

This document describes the actual input snapshots used by the committed notebooks. Dataset distribution URLs, versions and redistribution terms have not yet been independently established. The filenames and dataset names alone do not identify a specific upstream distribution or license.

| Input snapshot | Shape (rows × columns, including target) | Target | Recorded SHA-256 |
|---|---|---|---|
| [Diabetes](diabete/data/raw/diabetes.csv) | 768 × 9 | Outcome | `e25ebf48cce3c03cacbbdd007e356ad0a2f7818747cf471f79371f9753869697` |
| [Water Potability](water/data/raw/water_potability.csv) | 3276 × 10 | Potability | `904004bde729bfe3d2e195f46343bceead09e32a0eb95bb8184e7e20e029b2bf` |

Checksums above are reported in the notebooks' committed dataset summary files ([Diabetes](diabete/results/01_data_and_reference_model/dataset_summary.json), [Water](water/results/01_data_and_reference_model/dataset_summary.json)). They identify the experimental snapshots; they do not certify upstream provenance or legal rights. Verify locally with `Get-FileHash <path> -Algorithm SHA256` (PowerShell) or `sha256sum <path>` (Linux).

## Data handling

- Diabetes: eight predictors; the supplied input has no explicit missing values. Any preprocessing that occurred before the supplied snapshot is not established. The intervention protocol uses positive TRAIN medians for the designated sentinel features; this does not establish how upstream zeros were handled.
- Water: nine predictors; 1,434 missing entries are recorded. The model uses native XGBoost missing-value handling. Robustness is evaluated on observed values of the perturbed feature; the intervention agreement protocol can replace missing entries. Derived train/validation/test CSVs are also committed under `water/data/processed/`.
- Both experiments retain their split assignments, configurations and summary statistics in step 01 output directories.

## Outstanding checks before long-term public release

For each input snapshot, the maintainers should record the exact source URL, dataset creator or distributor, version or access date, license text/link and any preprocessing before download. Confirm rights to redistribute both the original snapshots and derived artifacts. If redistribution is not permitted or cannot be established, replace the committed dataset files with instructions for obtaining authorized copies and address previously published Git history as appropriate.

The presence of data, notebooks, or model files in a public GitHub repository does not itself grant permission to reuse or redistribute them. An explicit software license has not been selected; no license is asserted for the code or third-party inputs in this documentation. The maintainers must approve a software license separately, without extending it to third-party datasets unless their terms permit it.
