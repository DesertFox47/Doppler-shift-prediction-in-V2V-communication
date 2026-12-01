# Doppler Shift Prediction in V2V Communication

A machine learning experiment that predicts the Doppler-shifted frequency in a vehicle-to-vehicle (V2V) link from vehicle velocities and acceleration, using synthetic data and scikit-learn classifiers.

## Overview

1. **Generate data:** simulate random vehicle pairs on a 5.9 GHz carrier.
2. **Train a model:** fit a k-Nearest Neighbors (KNN) classifier to predict the observed frequency.
3. **Compare models:** measure accuracy and training time for five classifiers.

## Repository structure

```
.
├── cal_data.py            # Synthetic data generator
├── doppler_shift_ML.py    # KNN training, evaluation and accuracy-vs-k plot
├── compare.py             # Comparison of five classifiers
├── data_forged.csv        # Generated dataset (10,000 rows)
└── traindataset/
    └── data_forged.csv    # Copy of the dataset used for training
```

## Requirements

Python 3 and the following packages:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
```

## Usage

Run all commands from the repository root.

### 1. Generate data (optional)

A dataset is already included. To create a new one:

```bash
python cal_data.py
```

This overwrites `data_forged.csv` in the root folder. The training scripts read from `traindataset/`, so copy the new file there:

```bash
cp data_forged.csv traindataset/
```

The training scripts load and combine **every** `.csv` file in `traindataset/`.

### 2. Train and evaluate KNN

```bash
python doppler_shift_ML.py
```

Prints the target type, one sample prediction with its true value, and the test accuracy for `k = 197`. It then plots training and test accuracy for `k` from 1 to 99.

### 3. Compare classifiers

```bash
python compare.py
```

Trains each model, prints training times and test accuracies, and shows both as bar charts.

## Dataset

| Column | Description | Generation |
|---|---|---|
| `V1`, `V2` | Velocities of the two vehicles | Uniform random, 0 to 10,000 |
| `x_acc`, `y_acc`, `z_acc` | Acceleration components | Uniform random, 0 to 1,000 |
| `angle_degrees` | Angle between the vehicles' velocities | Uniform random, 0 to 360 |
| `observed_frequency` | Doppler-shifted frequency (GHz) | `f * (c + V1) / (c + V2)` |
| `gain` | `observed_frequency / f` | Derived |
| `observed_frequency_t5` | Observed frequency after 5 s | Uses updated `V1` |
| `gain_t5` | Gain after 5 s | Derived |
| `angle_degrees_t5` | Angle after 5 s | Derived with `arccos` |

The velocity after 5 seconds is `V1 + 5 * sqrt(x_acc² + y_acc² + z_acc²)`. `V2` is held constant. Samples that raise an error (such as an invalid `arccos` input) are discarded and redrawn.

## Method

- **Features:** `V1`, `V2`, `x_acc`, `y_acc`, `z_acc`
- **Target:** `observed_frequency`, truncated to an integer and treated as a class label (98 classes in the included dataset)
- **Split:** 80% training, 20% testing (`random_state=42`)

## Results

Test accuracy on the included dataset (scikit-learn 1.9.1):

| Model | Settings | Accuracy |
|---|---|---|
| Bagging | default | 85.25% |
| Random Forest | default | 80.00% |
| KNN | default (`k = 5`) | 79.95% |
| Extra Trees | default | 77.05% |
| KNN | `k = 197` | 70.85% |
| SGD | default | 19.55% |

Bagging, Random Forest, Extra Trees and SGD have no fixed random seed, so their results vary between runs. For reference, always predicting the most common class would score about 14% on the full dataset.

## Limitations

- **Simplified physics:** `c` is set to `3` in `cal_data.py`, not the speed of light (about 3 × 10⁸ m/s). The frequency values are therefore not physically realistic.
- **Angle not used:** the Doppler formula ignores the angle between the vehicles.
- **Current time only:** the models predict the frequency at `t = 0`, not `observed_frequency_t5`. At `t = 0` the target depends only on `V1` and `V2`.
- **Classification of a continuous value:** regression would suit this target better.
- **Unrealistic ranges:** velocities and accelerations are far beyond those of real vehicles.
- **No feature scaling:** this can affect KNN and SGD.

## Possible improvements

- Use the physical speed of light and include the angle in a radial-velocity Doppler model.
- Use realistic velocity and acceleration ranges.
- Predict `observed_frequency_t5` with regression models, reporting MAE or RMSE.
- Seed the data generator and models for reproducibility.
