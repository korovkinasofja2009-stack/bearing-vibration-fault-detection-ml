# bearing-vibration-fault-detection-ml
# Vibration-Based Condition Monitoring of Rolling-Element Bearings Using FFT and Machine Learning

An experimental, leakage-free study on early bearing fault detection using time-domain vibration indicators, Fast Fourier Transform (FFT) spectral descriptors, and unsupervised anomaly detection models on the **NASA IMS Bearing Dataset (`2nd_test`)**.

## Key Experimental Results (`2nd_test`, Bearing 1, 163.8 h Run-to-Failure)

| Method | Detection Time (h) | Lead Time Before Failure (h) | Healthy False Alarm Rate | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **RMS Baseline ($\mu + 3\sigma$)** | 88.7 | 75.2 | 3.50% | 0.996 | 0.996 | 0.996 | 0.996 |
| **Kurtosis Baseline ($\mu + 3\sigma$)** | 107.8 | 56.0 | **0.25%** | 1.000 | 0.666 | 0.799 | 0.922 |
| **Isolation Forest (7 features)** | 92.5 | 71.3 | 1.00% | 0.995 | 0.956 | 0.975 | 0.999 |
| **One-Class SVM (7 features)** | **73.2** | **90.7** | 5.50% | 0.946 | 1.000 | 0.972 | 1.000 |

## Visualizations

### 1. Time-Domain & BPFO Feature Evolution
![Feature Evolution](fig1_feature_evolution.png)

### 2. FFT Frequency Spectra Across Degradation Stages
![FFT Spectra](fig2_fft_spectra.png)

### 3. Early Fault Detection: Machine Learning vs. Statistical Baseline
![Early Detection](fig3_early_detection.png)

### 4. ROC Curves on Unseen Test Horizon
![ROC Curves](fig4_roc_curves.png)

## Reproducibility
- Full pipeline and code: `Untitled2.ipynb` (rename to `vibration_fft_ml_experiment.ipynb` if desired)
- Extracted feature dataset: `ims_2nd_test_features.csv`
- SHA-256 dataset audit prefix: `e0e5c058f7220673...`

## Author
**Sofia Korovkina** — Gymnasium No. 65, Ulyanovsk, Russia
