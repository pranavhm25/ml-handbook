# Classification Frameworks: Logistic & Softmax Models

### Binary Logistic Regression
Passes standard linear outputs through a **Sigmoid function** to map raw scores into real probabilities bounded strictly between 0 and 1:

$$\sigma(z) = \frac{1}{1 + e^{-z}}$$

### Multiclass Softmax Regression
Generalizes classification to multiple categories by transforming a raw vector of numbers (logits) into normalized probabilities that sum up to exactly 1.0:

$$P(y = j \mid \mathbf{x}) = \frac{e^{\mathbf{w}_j^T \mathbf{x}}}{\sum_{k=1}^{K} e^{\mathbf{w}_k^T \mathbf{x}}}$$

* **Evaluation Metrics**: Models are assessed via Accuracy, Precision, Recall, F1-score, and Confusion Matrices.