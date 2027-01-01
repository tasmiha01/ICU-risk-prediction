# ICU Risk Prediction from Incomplete Health Records

Can we predict in-hospital death from the first 48 hours of an ICU stay, when many measurements are missing?

This is a small learning project on the PhysioNet/CinC Challenge 2012 dataset (set A, 4,000 patients, 13.8% in-hospital mortality).

## Results

The random forest was selected by cross-validation and then evaluated once on 800 held-out patients.

| Model (test set) | AUROC (95% CI) | AUPRC (95% CI) |
|---|---|---|
| **Random forest (selected)** | **0.874** (0.842 to 0.902) | **0.549** (0.455 to 0.644) |
| Logistic regression (baseline) | 0.863 (0.830 to 0.896) | 0.509 (0.419 to 0.619) |

A random guess would give an AUROC of 0.5 and an AUPRC of about 0.14.

![ROC and precision-recall curves](test_curves.png)

Five-fold cross-validation on the 3,200 training patients:

| Model | Features | AUROC (mean ± std) | AUPRC (mean ± std) |
|---|---|---|---|
| Random forest | 155 | 0.836 ± 0.014 | 0.475 ± 0.040 |
| Random forest, with measurement counts | 192 | 0.836 ± 0.012 | 0.472 ± 0.027 |
| Logistic regression | 155 | 0.824 ± 0.024 | 0.454 ± 0.047 |
| Logistic regression, with measurement counts | 192 | 0.826 ± 0.023 | 0.453 ± 0.044 |
| PCA + logistic regression | 16 | 0.792 ± 0.028 | 0.418 ± 0.042 |
| VAE + logistic regression | 16 | 0.782 ± 0.024 | 0.375 ± 0.021 |

## What I learned

- **The random forest was only slightly ahead of logistic regression.** The confidence intervals overlap, so this is not a clear win.
- **Measurement counts did not help.** I expected them to, because tests are ordered based on clinical need. They made almost no difference, so I used the simpler feature set.
- **The VAE did not beat PCA.** Compressing 155 features into 16 kept part of the signal, but the VAE gave no advantage over the simpler method in this setup.

## Method

1. **Features:** each of the 37 measurements is summarised as mean, minimum, maximum and last value. Age, gender, height and ICU type are added.
2. **Missing values:** filled with the training median for logistic regression and random forest. The VAE receives a mask showing which values were measured, and its reconstruction loss uses only those.
3. **Evaluation:** all model choices were made with cross-validation on the training set. Imputation, scaling, PCA and the VAE were fitted on the training folds only.

![Missingness by variable](missingness.png)

Missingness ranges from about 2% for routine measurements such as heart rate to over 90% for Troponin I and cholesterol.

## Limitations

- Summary features lose the order and timing of measurements.
- Missing values can mean that a test was not needed or that data were lost, and the models cannot tell these apart. For example, 63 patients had no heart rate, but 59 of them had blood tests.
- Three patients had no measurements at all. I kept them, so their predictions rely mainly on age, gender and ICU type.
- Test scores were higher than cross-validation scores. With only about 110 deaths in the test set, part of this may be chance.
- Only one VAE configuration was tried, and the data come from a single challenge dataset. This is not a clinical tool.

## Next step

Model the measurements as a sequence, for example with a transformer. This is motivated by [SeqRisk](https://arxiv.org/abs/2409.12709) (Öğretir et al.), which combines a VAE with a transformer for survival prediction on irregular health records.

## How to run

1. Download `set-a.zip` and `Outcomes-a.txt` from [PhysioNet](https://physionet.org/content/challenge-2012/1.0.0/) and unzip `set-a.zip` in this folder. The data are not included in this repository.
2. Run `pip install -r requirements.txt`.
3. Open `icu_risk_prediction_clean.ipynb` and run all cells.

## Data and acknowledgements

Silva I, Moody G, Scott DJ, Celi LA, Mark RG. *Predicting in-hospital mortality of ICU patients: The PhysioNet/Computing in Cardiology Challenge 2012.* Computing in Cardiology, 2012.

I used an AI assistant (Claude) for help with code and explanations.
