# Task-2-Loom-Fault-Classifier-from-Vibration-Data

Loom Fault Classifier from Vibration Data

Project Overview

This project uses vibration signal processing and machine learning to classify four power-loom conditions: normal, bearing wear, belt slip and misalignment.

The dataset contains synthetic vibration recordings from 24 looms across three halls. Python, NumPy, Pandas, SciPy and Scikit-learn were used for analysis and modelling.

Results

Validation method| Macro-F1 (mean ± spread)

Baseline| 0.191 ± 0.002

Scheme A: Stratified 5-fold| 0.959 ± 0.016

Scheme B: Loom-wise GroupKFold| 0.782 ± 0.115


Scheme B is the more realistic estimate because recordings from the same loom are kept together. Scheme A can produce overly optimistic results because recordings from the same loom may appear in both training and validation sets.

Important Features

The three most important features were:

1. Running speed: Helps identify changes in rotational behaviour associated with mechanical faults.
2. Spectral centroid: Measures the distribution of vibration energy across frequencies and helps distinguish different vibration patterns.
3. Energy in 500–1000 Hz: Captures high-frequency vibration components that can indicate mechanical irregularities.

Error Analysis

Belt-slip recordings were frequently classified as normal. Misalignment and bearing-wear recordings were also sometimes confused with normal operation.

One possible improvement is to collect more recordings from different looms and halls, engineer additional fault-specific frequency features, and tune the model using loom-wise validation.

Limitations

The dataset is synthetic and contains a limited number of looms. Its performance may not represent real industrial machines or different operating environments.

Conclusion

The Random Forest classifier achieved promising results, but the loom-wise validation score of 0.782 is the more trustworthy estimate of performance on previously unseen looms. Further testing with real-world vibration data is necessary before practical use.

Note: This model is an educational prototype and must not be used for real-world machine safety decisions.
