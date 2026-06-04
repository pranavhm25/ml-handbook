# The Bias-Variance Tradeoff & Model Diagnostics



* **High Bias (Underfitting)**: The model is too simplistic to capture the true underlying patterns (e.g., fitting a linear line to a complex sine wave).
* **High Variance (Overfitting)**: The model perfectly models the training data, capturing random noise and failing to generalize to unseen test validation datasets.
* **Evaluation Framework**: Implemented validation splits (60% Train, 20% Val, 20% Test) to diagnose exactly where performance metrics diverge.