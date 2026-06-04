# Decision Trees & Boosting Systems

### Decision Trees
* Splits data fields step-by-step using structural criteria like **Information Gain** or **Gini Impurity**.
* **Mitigation of Overfitting**: Implemented via tree parameter constraints (like `max_depth`) or post-training structural pruning.

### Boosting Ensembles
Ensembles train weak predictors (shallow stumps) sequentially, forcing later trees to target and weight preceding error states.
* **AdaBoost**: Iterative sample point weight recalibrations.
* **Gradient Boosting**: Direct optimization of an analytical loss function.
* **XGBoost**: Highly optimized engineering variation using cache handling and pruning regularizations.