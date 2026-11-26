# Hand-movement-prediction-for-prosthetics

End-to-end Machine Learning and Deep Learning pipeline for classifying hand gestures from 8-channel sensor time-series data (40 ms windows, 4 classes).

## Key Improvements & Methodology
* **Leakage-Free Preprocessing:** Replaced random splitting with repetition-based data splitting and training-only feature scaling to prevent data leakage.
* **Training Optimization:** Switched to categorical cross-entropy loss and implemented validation loss monitoring.
* **Model Benchmarking:** Evaluated and compared Deep Learning architectures (**LSTM/RNN, CNN, Hybrid RNN-CNN**) against classical ML models (**SVM, k-NN, Multinomial Logistic Regression, Boosting**).
* **Generalization Analysis:** Assessed cross-dataset transfer learning performance on the **NinaPro** dataset (52 hand movements).

## Results
* **Best Model:** Optimized RNN architecture achieved **~97% accuracy** (improving upon the 93.17% baseline).
* **Comparable Models:** CNN, Hybrid RNN-CNN, and Boosting methods reached **94–96% accuracy**.

## How to Run
Click the **Open in Colab** badge at the top of the `.ipynb` notebook file to inspect and run the code directly in your browser.
