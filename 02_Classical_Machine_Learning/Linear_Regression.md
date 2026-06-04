# Linear Regression Engineering Foundations

### Ordinary Least Squares (OLS)
Mathematical derivation used to find the optimal slope ($m$) and intercept ($c$) from scratch using single-variable data loops:

$$m = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}$$

### Senior Blindspots & Production Extensions
* **Outlier Sensitivity**: Because OLS utilizes squared error parameters, severe outliers skew the decision boundary line drastically. Real-world mitigation relies on **Huber Loss**.
* **Gradient Descent Scales**: OLS requires massive memory matrix inversions ($O(n^3)$). Production scales shift to **Gradient Descent** iterative optimization.