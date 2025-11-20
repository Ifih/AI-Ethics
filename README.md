# COMPAS Recidivism Dataset Audit for Racial Bias

This project audits the COMPAS (Correctional Offender Management Profiling for Alternative Sanctions) dataset for racial bias in recidivism predictions. The analysis uses the AI Fairness 360 (AIF360) library to evaluate fairness metrics and highlights disparities, particularly in false positive rates between African-American and Caucasian groups.

## Description

The COMPAS dataset contains risk scores assigned to defendants for predicting recidivism (likelihood of re-offending within two years). This notebook loads the dataset, filters for relevant racial groups, computes key fairness metrics, and generates visualizations to illustrate potential biases in the risk assessment tool.

Key analyses include:
- Disparate Impact
- Statistical Parity Difference
- False Positive Rates by race
- Distribution of decile scores

## Installation

1. Ensure you have Python 3.7+ installed.
2. Install the required dependencies using pip:

   ```
   pip install pandas matplotlib aif360 scikit-learn numpy
   ```

   Note: AIF360 may require additional setup; refer to the [official AIF360 documentation](https://aif360.readthedocs.io/en/stable/) for installation details.

## Usage

1. Clone or download the repository.
2. Open the `compas_audit.ipynb` notebook in Jupyter Notebook or JupyterLab.
3. Run the cells sequentially to execute the analysis.
4. The notebook will load the data from the ProPublica GitHub repository, perform computations, and display results and plots.

## Dependencies

- pandas: For data manipulation
- matplotlib: For plotting visualizations
- aif360: For fairness metrics computation
- scikit-learn: For confusion matrix calculations
- numpy: For numerical operations

## Outputs

The notebook generates the following outputs:

- **Console Output:**
  - Disparate Impact ratio
  - Statistical Parity Difference
  - False Positive Rates for African-American and Caucasian groups

- **Visualizations:**
  - Bar chart comparing False Positive Rates by race (saved as `fpr_bar.png`)
  - Histogram showing distribution of decile scores by race (saved as `decile_hist.png`)

## Notes

- The dataset is sourced from ProPublica's analysis: https://github.com/propublica/compas-analysis
- In this analysis, Caucasian is treated as the privileged group, and African-American as unprivileged, based on common fairness definitions for this dataset.
- High decile scores (>5) are considered "high risk" predictions.
- This is an educational audit; for real-world applications, consult domain experts and legal guidelines.

## License

This project is for educational purposes. The COMPAS dataset is publicly available under ProPublica's terms.
