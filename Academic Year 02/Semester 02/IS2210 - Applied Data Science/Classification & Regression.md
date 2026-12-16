This topic note details supervised classification and regression algorithms, covering binary/multi-class/multi-label/imbalanced problem formulations, K-Nearest Neighbors (KNN), Naive Bayes, Logistic Regression, Simple Linear Regression with Gradient Descent, and rigorous evaluation via Confusion Matrices, ROC-AUC, and regression error metrics.

---

# 1. Supervised Classification Paradigms

**Classification** is a supervised machine learning task in which a model learns from labeled training examples to assign new, unseen inputs to **discrete, categorical class labels** (as opposed to continuous real numbers).

| Analytical Dimension | Classification | Regression |
| :--- | :--- | :--- |
| **Output Variable ($y$)** | Discrete category / class label (`Spam`, `Cat`, `Pass`) | Continuous numerical quantity (`$450,000`, `62.5 marks`, `28.4 °C`) |
| **Decision Objective** | Learn a decision boundary separating classes | Fit a line/curve/surface minimizing prediction residuals |
| **Common Algorithms** | Logistic Regression, KNN, Naive Bayes, SVM, Decision Trees, Random Forests | Linear/Multiple/Polynomial Regression, Ridge/Lasso, SVR, Decision Tree Regressor |
| **Primary Metrics** | Accuracy, Precision, Recall, $F_1$-Score, ROC-AUC | MAE, MSE, RMSE, $R^2$ |

## 1.1 Taxonomy of Classification Problems

- **Binary Classification:** Assigns each instance to one of **two mutually exclusive classes** (e.g., `Yes/No`, `True/False`, `0/1`, `Spam/Not Spam`). Common models include Logistic Regression, SVM, Decision Trees, Naive Bayes, and KNN.
- **Multi-Class Classification:** Assigns each instance to **exactly one** of $C > 2$ mutually exclusive class labels (e.g., classifying handwritten digits `0–9`, or predicting `Low / Medium / High` credit risk). Algorithms: KNN, Naive Bayes, Decision Trees, Random Forests, Gradient Boosting.
- **Multi-Label Classification:** Assigns **multiple non-exclusive labels simultaneously** to a single sample (e.g., tagging a movie as both `Action` and `Sci-Fi`, or diagnosing multiple co-occurring diseases from one chest X-ray). Implemented via specialized variants like Multi-Label Decision Trees, Random Forests, and Gradient Boosting.
- **Imbalanced Classification:** Occurs when one class vastly outnumbers another (e.g., $99.8\%$ legitimate card swipes vs. $0.2\%$ fraud). Standard models become biased toward predicting the majority class; mitigation requires **resampling techniques** (oversampling minority / undersampling majority) and threshold tuning.

---

# 2. Core Classification Algorithms

## 2.1 K-Nearest Neighbors (KNN)

KNN is a **non-parametric, instance-based ("lazy")** learning algorithm. Instead of fitting an explicit mathematical equation during training, KNN **memorizes the entire training dataset** and classifies a new query point at inference time by taking a **majority vote** among its $K$ closest training neighbors.

> [!info] Intuitive Analogy: Neighborhood Peer Preference
> If you want to predict whether a new student likes football without interviewing them directly, you look at their $K=5$ closest friends in the neighborhood: if 3 like football and 2 prefer cricket, you predict football by majority vote.

![K-Nearest Neighbors Geometry & Distance Metrics](Images/knn_and_distance_metrics.png)

### Step-by-Step KNN Execution ($K = 5$ Walkthrough)
1. **Select $K$:** Choose the neighborhood size (e.g., $K = 5$; odd values avoid binary ties).
2. **Compute Pairwise Distances:** Measure distance $d(\mathbf{x}_{\text{new}}, \mathbf{x}_i)$ from the query point to every stored training sample.
3. **Select Top-$K$ Neighbors:** Sort distances in ascending order and keep the $K$ closest points.
4. **Tally Class Votes:** Count how many of the $K$ neighbors belong to each class (e.g., Category A = 3 neighbors, Category B = 2 neighbors).
5. **Assign Winning Label:** Output the majority class (Category A).

### Distance Metrics (Continuous vs. Categorical)

- **Euclidean Distance ($L_2$ Norm — Continuous):** Straight-line distance between vectors $\mathbf{x}$ and $\mathbf{y}$ across $d$ dimensions:
  $$d_{\text{Euclidean}}(\mathbf{x}, \mathbf{y}) = \sqrt{\sum_{i=1}^{d} (x_i - y_i)^2}$$
- **Manhattan Distance ($L_1$ Norm — Continuous / Grid):** Sum of absolute axis-aligned differences (preferred in high-dimensional or grid-like spaces):
  $$d_{\text{Manhattan}}(\mathbf{x}, \mathbf{y}) = \sum_{i=1}^{d} |x_i - y_i|$$
- **Hamming Distance (Categorical Features):** Counts mismatches across categorical attributes, where each feature comparison yields $0$ if identical and $1$ if different:
  $$D_H(\mathbf{x}, \mathbf{y}) = \sum_{i=1}^{d} |x_i - y_i| \quad \text{where } \delta(x_i, y_i) = \begin{cases} 0 & \text{if } x_i = y_i \\ 1 & \text{if } x_i \neq y_i \end{cases}$$

### Choosing the Optimal $K$ Value
A very small $K$ (e.g., $K=1$) creates jagged decision boundaries sensitive to outliers and noise (**high variance / overfitting**), while an overly large $K$ smooths over local structure and introduces **high bias / underfitting**. Common selection strategies:
- **Cross-Validation:** Sweep candidate $K$ values via $k$-fold validation and select the $K$ maximizing validation accuracy/$F_1$.
- **Elbow Method:** Plot error rate against $K$ and pick the inflection "elbow" where marginal error reduction flattens.
- **Domain Knowledge:** Align $K$ with known cluster density or class structure.
- **Square-Root Heuristic:** Quick baseline initialization using $K \approx \sqrt{N}$, where $N$ is the total number of training samples.

```python
from sklearn.neighbors import KNeighborsClassifier

# Initialize KNN with K=3 neighbors using Euclidean distance (p=2)
knn = KNeighborsClassifier(n_neighbors=3, metric="minkowski", p=2)
knn.fit(X_train, y_train)          # Stores training data (O(1) computation)
y_pred = knn.predict(X_test)       # Searches neighbors at inference time
```

| Advantages of KNN | Limitations of KNN |
| :--- | :--- |
| - **Simple & Intuitive:** Easy to explain and reason about geometrically. | - **Slow Inference on Large Data:** $O(N \cdot d)$ distance scan per query. |
| - **Zero Training Time:** No optimization loop required (`fit` just stores data). | - **High Memory Footprint:** Must retain the entire training dataset in RAM. |
| - **Natural Multi-Class Support:** Voting scales effortlessly beyond 2 classes. | - **Sensitive to Noise & Scale:** Unscaled features or outliers distort distances. |

## 2.2 Naive Bayes Classification

Naive Bayes is a fast, probabilistic classifier grounded in **Bayes' Theorem** combined with the **"naive" conditional independence assumption**: all input features $x_1, x_2, \dots, x_n$ are assumed to be mutually independent given the class label $C$.

$$\mathbf{P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}}$$

For multiple features $\mathbf{x} = (x_1, \dots, x_n)$, conditional independence factorizes the joint likelihood into a simple product:

$$P(C \mid x_1, x_2, \dots, x_n) \propto P(C) \prod_{i=1}^{n} P(x_i \mid C)$$

### Four-Step Naive Bayes Pipeline
1. **Compute Prior Probabilities $P(C)$:** Proportion of each class in the training data.
2. **Compute Feature Likelihoods $P(x_i \mid C)$:** Frequency of each feature value within each class.
3. **Apply Bayes' Formula:** Multiply prior and likelihoods (divide by evidence $P(\mathbf{x})$ if normalized probabilities are needed) to obtain the posterior $P(C \mid \mathbf{x})$.
4. **Argmax Decision:** Assign the observation to whichever class yields the highest posterior probability.

### Worked Lecture Example: Weather & Sport Dataset ($N = 14$ Days)

From the lecture frequency & likelihood tables (5 `No` days, 9 `Yes` days; 4 `Overcast`, 5 `Sunny`, 5 `Rainy`):

| Weather | `No` Count | `Yes` Count | Prior $P(\text{Weather})$ | Likelihood $P(\text{Weather} \mid \text{No})$ | Likelihood $P(\text{Weather} \mid \text{Yes})$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Overcast** | 0 | 4 | $4/14 = 0.29$ | $0/5 = 0.00$ | $4/9 = 0.44$ |
| **Sunny** | 2 | 3 | $5/14 = 0.36$ | $2/5 = 0.40$ | $3/9 = 0.33$ |
| **Rainy** | 3 | 2 | $5/14 = 0.36$ | $3/5 = 0.60$ | $2/9 = 0.22$ |
| **Total** | **5** | **9** | **$1.00$** | $P(\text{No}) = 5/14 = 0.36$ | $P(\text{Yes}) = 9/14 = 0.64$ |

**Query: Predict `Play` when `Weather = Overcast`:**
- **Posterior for `Play = Yes`:**
  $$P(\text{Yes} \mid \text{Overcast}) = \frac{P(\text{Overcast} \mid \text{Yes}) \times P(\text{Yes})}{P(\text{Overcast})} = \frac{0.44 \times 0.64}{0.29} \approx \mathbf{0.98}$$
- **Posterior for `Play = No`:**
  $$P(\text{No} \mid \text{Overcast}) = \frac{P(\text{Overcast} \mid \text{No}) \times P(\text{No})}{P(\text{Overcast})} = \frac{0 \times 0.36}{0.29} = \mathbf{0}$$
- **Decision:** Since $0.98 > 0$, the classifier predicts **Play = Yes**.

**Multi-Feature Extension (`Weather = Overcast` AND `Temp = Mild`):**
Using conditional independence, the likelihood factorizes directly:
$$P(\text{Overcast}, \text{Mild} \mid \text{Yes}) = P(\text{Overcast} \mid \text{Yes}) \times P(\text{Mild} \mid \text{Yes})$$

> [!warning] Zero-Frequency Pitfall & Laplace Smoothing
> Notice above that $P(\text{Overcast} \mid \text{No}) = 0$ completely zeroes out the product for `No`, even if other features strongly point to `No`. In production Naive Bayes (e.g., text spam filtering), **Laplace smoothing ($\alpha = 1$)** adds a pseudocount to every numerator so rare unseen combinations never collapse posterior probabilities to zero.

## 2.3 Logistic Regression

Despite its name, **Logistic Regression is a binary classification algorithm**. Rather than outputting an unbounded real number like Linear Regression, it passes a linear combination of features $z = \beta_0 + \mathbf{w}^T \mathbf{x}$ through the **Sigmoid (Logistic) function**, squeezing any real number into a calibrated probability $p \in (0, 1)$:

$$\sigma(z) = \frac{1}{1 + e^{-z}}$$

![Logistic Regression Sigmoid & Simple Linear Regression Residuals](Images/sigmoid_and_linear_regression.png)

### Five-Step Prediction Flow
1. **Compute Linear Logit:** Evaluate $z = \beta_0 + \beta_1 x_1 + \dots + \beta_d x_d$.
2. **Apply Sigmoid Activation:** Transform $z$ into probability $p = \sigma(z) \in (0, 1)$.
3. **Interpret Probability:** Values near $0$ indicate strong evidence for Class 0; values near $1$ indicate Class 1.
4. **Apply Decision Threshold:** Standard cutoff is $0.5$ (tunable via ROC analysis for imbalanced costs).
5. **Emit Discrete Class:**
   - If $p \ge 0.5 \implies \text{Predicted Class} = 1$ (e.g., $p = 0.8 \to \text{Class } 1$)
   - If $p < 0.5 \implies \text{Predicted Class} = 0$ (e.g., $p = 0.2 \to \text{Class } 0$)

---

# 3. Regression Modeling & Optimization

**Regression** predicts continuous numerical outcomes by modeling functional relationships between predictor features $\mathbf{x}$ and a continuous target $y \in \mathbb{R}$ (e.g., study hours $\to$ exam marks, floor area $\to$ house price, today's weather $\to$ tomorrow's temperature).

## 3.1 Regression Taxonomy

- **Simple Linear Regression:** Models a straight-line relationship using **one** independent predictor $x$.
- **Multiple Linear Regression:** Extends linear modeling to **two or more** input features ($\hat{y} = \beta_0 + \beta_1 x_1 + \dots + \beta_d x_d$).
- **Polynomial Regression:** Fits curved non-linear relationships by introducing polynomial feature powers ($x^2, x^3, \dots$).
- **Regularized Regression (Ridge & Lasso):** Adds $L_2$ (Ridge) or $L_1$ (Lasso) weight penalties to the loss function to prevent overfitting and shrink/zero-out noisy coefficients.
- **Non-Linear Regression:** Captures arbitrary complex manifolds via KNN Regression, Decision Trees, or Support Vector Regression (SVR).

## 3.2 Simple Linear Regression & Gradient Descent

Simple Linear Regression fits a straight line $\hat{y} = \beta_0 + \beta_1 x$ that minimizes the **residuals** ($e_i = y_i - \hat{y}_i$) across all observations:
- **$\beta_0$ (Intercept):** Predicted baseline value of $y$ when $x = 0$.
- **$\beta_1$ (Slope):** Expected change in $y$ for every $1$-unit increase in $x$.
- **Worked Lecture Example ($\hat{y} = 26 + 9x$):** Each extra hour of study adds roughly $9$ exam marks. A student studying $4\text{ hours}$ is predicted to score $26 + 9(4) = \mathbf{62\text{ marks}}$, and $6\text{ hours}$ yields $26 + 9(6) = \mathbf{80\text{ marks}}$.

### Hypothesis Space, Cost Function & Optimization
- **Hypothesis Space:** The infinite family of all possible straight lines defined by varying $(\beta_0, \beta_1)$.
- **Loss / Cost Function:** Quantifies aggregate prediction discrepancy between actual values $y_i$ and predicted values $\hat{y}_i$—most commonly **Mean Squared Error (MSE)**.
- **Gradient Descent:** An iterative optimization algorithm that repeatedly updates $(\beta_0, \beta_1)$ in the opposite direction of the cost function's gradient until MSE reaches its global minimum.

```python
from sklearn.linear_model import LinearRegression

X = [[1], [2], [3], [4], [5]]   # Input feature: hours studied
y = [35, 45, 50, 65, 70]        # Continuous target: exam marks

model = LinearRegression()
model.fit(X, y)

print(model.intercept_, model.coef_)   # Expected: 26.0, [9.0]
print(model.predict([[6]]))            # Expected: [80.0]
```

---

# 4. Model Evaluation Metrics

Choosing the right evaluation metric depends on the problem type, business costs of false alarms vs. missed detections, and class balance.

## 4.1 Classification Metrics

![Confusion Matrix Anatomy & ROC-AUC Curves](Images/confusion_matrix_and_roc_auc.png)

### The Confusion Matrix & Error Types
A $2 \times 2$ **Confusion Matrix** cross-tabulates predicted classes against known ground-truth labels:
- **True Positive (TP):** Actual Positive, Predicted Positive (correct detection).
- **True Negative (TN):** Actual Negative, Predicted Negative (correct rejection).
- **False Positive (FP — Type I Error):** Actual Negative, Predicted Positive (false alarm).
- **False Negative (FN — Type II Error):** Actual Positive, Predicted Negative (missed detection).

### Core Classification Formulas (Worked Lecture Example: $TP=10, TN=12, FP=1, FN=2$)

| Metric | KaTeX Formula | Worked Calculation | What It Answers |
| :--- | :--- | :--- | :--- |
| **Accuracy** | $$\frac{TP + TN}{TP + TN + FP + FN}$$ | $\frac{10 + 12}{10 + 12 + 1 + 2} = \frac{22}{25} = \mathbf{88\%}$ | Overall fraction of predictions that were correct. |
| **Precision** | $$\frac{TP}{TP + FP}$$ | $\frac{10}{10 + 1} = \frac{10}{11} \approx \mathbf{91\%}$ | Of all samples flagged positive, how many truly were positive? |
| **Recall (TPR)** | $$\frac{TP}{TP + FN}$$ | $\frac{10}{10 + 2} = \frac{10}{12} \approx \mathbf{83\%}$ | Of all actual positives in reality, how many did the model catch? |
| **$F_1$-Score** | $$\frac{2 \times \text{Precision} \times \text{Recall}}{\text{Precision} + \text{Recall}}$$ | $\frac{2 \times 0.91 \times 0.83}{0.91 + 0.83} \approx \mathbf{0.87}$ | Harmonic mean balancing Precision and Recall on a single scale. |

> [!important] Why Accuracy Fails on Imbalanced Datasets
> In a cancer screening or fraud dataset where only $1\%$ of cases are positive, a trivial model that predicts `Negative` for *every* sample achieves **$99\%$ Accuracy** while having **$0\%$ Recall**! Always inspect **Precision, Recall, $F_1$-Score, and ROC-AUC** whenever classes are skewed or asymmetric error costs exist.

### ROC Curve & Area Under the Curve (AUC)
- **ROC Curve:** Plots **True Positive Rate (Recall)** on the $y$-axis against **False Positive Rate ($\text{FPR} = \frac{FP}{FP+TN}$)** on the $x$-axis across all classification probability thresholds, helping engineers choose an operating threshold.
- **AUC Interpretation:**
  - **$\text{AUC} = 1.0$:** Perfect classifier separating all positives from negatives without error.
  - **$\text{AUC} = 0.5$:** Random guessing (diagonal baseline—no discriminative power).
  - **$\text{AUC} < 0.5$:** Worse than random guessing (the model's predictions are systematically inverted).

## 4.2 Regression Metrics

| Metric | KaTeX Formula | Properties & Interpretation |
| :--- | :--- | :--- |
| **MAE** (Mean Absolute Error) | $$\text{MAE} = \frac{1}{n} \sum_{i=1}^{n} \lvert y_i - \hat{y}_i \rvert$$ | Linear penalty in original target units; robust to extreme outliers. |
| **MSE** (Mean Squared Error) | $$\text{MSE} = \frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2$$ | Squares residuals, heavily penalizing large errors; smooth and differentiable for Gradient Descent. |
| **RMSE** (Root Mean Squared Error) | $$\text{RMSE} = \sqrt{\text{MSE}} = \sqrt{\frac{1}{n} \sum_{i=1}^{n} (y_i - \hat{y}_i)^2}$$ | Restores original target units while retaining sensitivity to large errors. |
| **$R^2$** (Coefficient of Determination) | $$R^2 = 1 - \frac{\sum_{i=1}^{n} (y_i - \hat{y}_i)^2}{\sum_{i=1}^{n} (y_i - \bar{y})^2}$$ | Fraction of target variance explained by the model relative to predicting the mean $\bar{y}$ ($1.0$ is ideal). |

---

# 5. Worked Lecture Exercise: Email Spam Classifier Audit

A spam classifier was evaluated on 10 emails with the following ground-truth and predicted labels (Positive class = `Spam`, Negative class = `Not Spam`):

| Email | Actual Label | Predicted Label | Classification Outcome |
| :---: | :---: | :---: | :---: |
| 1 | Spam | Spam | **TP** |
| 2 | Spam | Spam | **TP** |
| 3 | Spam | Not Spam | **FN** |
| 4 | Spam | Not Spam | **FN** |
| 5 | Not Spam | Spam | **FP** |
| 6 | Not Spam | Spam | **FP** |
| 7 | Not Spam | Not Spam | **TN** |
| 8 | Not Spam | Not Spam | **TN** |
| 9 | Not Spam | Not Spam | **TN** |
| 10 | Not Spam | Not Spam | **TN** |

## 5.1 Constructed Confusion Matrix

| | Actual: **Spam (Positive)** | Actual: **Not Spam (Negative)** |
| :--- | :---: | :---: |
| **Predicted: Spam (Positive)** | $TP = \mathbf{2}$ | $FP = \mathbf{2}$ |
| **Predicted: Not Spam (Negative)** | $FN = \mathbf{2}$ | $TN = \mathbf{4}$ |

## 5.2 Computed Metrics & Verdict

- **Accuracy:** $\frac{TP + TN}{N} = \frac{2 + 4}{10} = \frac{6}{10} = \mathbf{60\%}$
- **Precision:** $\frac{TP}{TP + FP} = \frac{2}{2 + 2} = \frac{2}{4} = \mathbf{50\%}$
- **Recall (TPR):** $\frac{TP}{TP + FN} = \frac{2}{2 + 2} = \frac{2}{4} = \mathbf{50\%}$
- **$F_1$-Score:** $\frac{2 \times 0.50 \times 0.50}{0.50 + 0.50} = \frac{0.50}{1.00} = \mathbf{0.50\ (50\%)}$
- **Diagnostic Conclusion:** **No, this model is not good at detecting spam.** With $50\%$ Recall, it allows half of all malicious/spam emails straight into the inbox ($FN = 2$). Simultaneously, with $50\%$ Precision, half of every spam alert it raises is a false positive blocking legitimate mail ($FP = 2$). On the positive class, it performs no better than flipping a fair coin.

---

# Lecture Notes
![[IS2210 - 05. Classification & Regression.pdf]]
