# Superconducting Critical Temperature Prediction

A scientific machine learning project at the intersection of condensed matter physics, materials science, and artificial intelligence.

This project investigates the prediction of superconducting critical temperatures (Tc) using composition-based physicochemical descriptors and advanced regression algorithms.

## Key Results

| Metric | Final XGBoost Model |
|---|---:|
| Test R² | 0.9254 |
| Test RMSE | 9.4770 K |
| Test MAE | 5.5337 K |
| RMSE Reduction vs. Baseline | 72.70% |

## Scientific Motivation

Predicting the critical temperature of superconducting materials is an important challenge in condensed matter physics and computational materials science.

This project investigates whether statistical descriptors of elemental properties can provide accurate predictions of superconducting critical temperatures and identifies the most relevant physicochemical properties.

## Dataset

The UCI Superconductivity Dataset contains 21,263 observations and 81 composition-based input features.

After removing duplicate observations, 21,197 samples were retained.

The input descriptors represent:

- Atomic mass
- First ionization energy
- Atomic radius
- Density
- Electron affinity
- Fusion heat
- Thermal conductivity
- Valence
- Number of constituent elements

Dataset: [UCI Superconductivity Dataset](https://doi.org/10.24432/C53P47)

## Methodology

- Exploratory data analysis
- Duplicate removal and data quality verification
- Chemical-formula-aware data splitting
- Five-fold Group Cross-Validation
- Hyperparameter optimization
- Independent test evaluation
- Residual and temperature-dependent error analysis
- XGBoost gain importance
- Grouped permutation importance

### Data Splitting

| Dataset | Samples | Unique Formulas |
|---|---:|---:|
| Training | 14,705 | 10,845 |
| Validation | 3,270 | 2,324 |
| Test | 3,222 | 2,325 |

Identical chemical formula strings were excluded from overlapping between the three subsets.

## Model Comparison

| Model | CV RMSE (K) | Validation RMSE (K) | Validation MAE (K) | Validation R² |
|---|---:|---:|---:|---:|
| Ridge Regression | 17.7633 | 17.3941 | 13.2936 | 0.7533 |
| Random Forest | 9.9806 | 9.6881 | 5.5059 | 0.9235 |
| XGBoost | 9.8688 | 9.5714 | 5.7016 | 0.9253 |

XGBoost was selected based on validation RMSE and retrained on the combined training and validation sets.

## Experimental vs. Predicted Critical Temperature

![Prediction Results](figures/actual_vs_predicted.png)

The final model explains approximately 92.54% of the target variance in the independent test set.

## Physical Property Importance

![Physical Property Importance](figures/physical_property_importance.png)

Grouped permutation importance identifies elemental thermal conductivity descriptors as the most influential group of predictors.

| Physical Property | RMSE Increase (K) |
|---|---:|
| Thermal Conductivity | 13.5175 |
| Valence | 7.0097 |
| Atomic Radius | 5.6292 |
| Electron Affinity | 5.5727 |
| Atomic Mass | 4.1669 |
| Density | 3.0445 |
| First Ionization Energy | 1.7095 |
| Fusion Heat | 1.4368 |
| Number of Elements | 0.0150 |

These results represent predictive importance rather than evidence of physical causality.

## Residual Analysis

![Residual Distribution](figures/residual_distribution.png)

The residual distribution is concentrated near zero, although prediction uncertainty and large errors remain for some materials.

### Temperature-Dependent Performance

| Temperature Range | Test Samples | MAE (K) |
|---|---:|---:|
| 0–10 K | 1,161 | 2.491 |
| 10–30 K | 701 | 5.463 |
| 30–77 K | 703 | 8.460 |
| 77–100 K | 544 | 7.156 |
| Above 100 K | 113 | 11.217 |

The model exhibits larger absolute prediction errors for superconductors with critical temperatures above 100 K.

## Scientific Limitations

- Composition-based descriptors do not explicitly encode crystal structures, electronic band structures, or phonon spectra.
- Formula-aware splitting does not guarantee generalization to entirely unseen material families.
- Correlated descriptors may influence feature importance estimates.
- Grouped permutation can generate physically unrealistic descriptor combinations.
- The model predicts Tc for superconducting materials rather than determining whether arbitrary materials are superconducting.
- Hyperparameter optimization is limited to the investigated search spaces.

## Future Research

- Crystal-structure-based machine learning
- Electronic and phonon descriptors
- Material-family-aware cross-validation
- Uncertainty quantification
- Physics-informed machine learning

## Technologies

Python · NumPy · Pandas · Scikit-learn · SciPy · XGBoost · Matplotlib · Seaborn · Jupyter Notebook

## Reproducibility

1. Clone this repository.
2. Create a Python virtual environment.
3. Install the dependencies using `pip install -r requirements.txt`.
4. Download `train.csv` and `unique_m.csv` from the UCI dataset page.
5. Place both files inside the `data/` directory.
6. Open `superconductivity_prediction.ipynb` and execute all cells.

The trained model, evaluation results, optimized hyperparameters, and figures are included in the repository.

Random seed: 42.

## References

Hamidieh, K. (2018). *A data-driven statistical model for predicting the critical temperature of a superconductor*. Computational Materials Science, 154, 346–354.

https://doi.org/10.1016/j.commatsci.2018.07.052

Dataset DOI: https://doi.org/10.24432/C53P47

## License

The project code is released under the MIT License.

The original dataset is licensed separately under CC BY 4.0.

## Author

**Javad Hazbavi**

B.Sc. in Physics — University of Tehran

M.Sc. Student in Computer Engineering — University of Zanjan

Research interests: Machine Learning, Scientific Computing, Computational Physics, and Artificial Intelligence.