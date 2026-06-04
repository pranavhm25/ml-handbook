```markdown
# Statistical Distributions in Applied Machine Learning

### 1. Gaussian (Normal) Distribution
* **Behavior**: Symmetrical bell curve centered around mean ($\mu$) with variance ($\sigma^2$).
* **Real-World Dataset**: NHANES (Human anatomy tracking records).
* **Target ML Models**: Linear Regression, Gaussian Naive Bayes.

### 2. Poisson Distribution
* **Behavior**: Probability of a discrete number of independent events occurring over a fixed time interval ($\lambda$).
* **Real-World Dataset**: NYC Bicycle Counts across city bridges.
* **Target ML Models**: Poisson Regression (Generalized Linear Models / GLMs).

### 3. Gamma Distribution
* **Behavior**: Continuous, right-skewed distribution bounded at zero ($X > 0$).
* **Real-World Dataset**: Auto Insurance Claim Amounts.
* **Target ML Models**: Gamma GLM or `XGBoost` tuned with a `reg:gamma` objective function.