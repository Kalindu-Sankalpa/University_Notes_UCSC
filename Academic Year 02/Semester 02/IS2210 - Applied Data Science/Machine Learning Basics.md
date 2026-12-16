This topic note covers foundational machine learning concepts, the six-stage ML workflow, train-validation-test partitioning, supervised vs. unsupervised learning paradigms, bias-variance generalization diagnostics (underfitting and overfitting), and practical task selection with worked lecture activities.

---

# 1. Foundations of Machine Learning

Machine learning (ML) is the subfield of artificial intelligence focused on algorithms that **learn statistical patterns directly from training data** rather than following explicitly hard-coded `if-else` rules, enabling systems to make accurate inferences on new, unseen inputs.

> [!info] Real-World Analogy: Learning to Diagnose vs. Following a Static Flowchart
> Traditional rule-based software is like a rigid medical handbook with fixed thresholds ("if fever $> 38^\circ\text{C}$ and cough, prescribe X"). Machine learning is like an experienced clinician who studies thousands of past patient charts, internalizes subtle multi-symptom interactions, and generalizes that judgment to diagnose a patient they have never met before.

## 1.1 Anatomy of a Machine Learning Dataset

In tabular machine learning, data is organized as a matrix $\mathbf{X} \in \mathbb{R}^{n \times d}$ (with an optional target vector $\mathbf{y}$):

| Name | FName | City | Age | Salary |
| :--- | :--- | :---: | :---: | :---: |
| Smith | John | 3 | 35 | \$280 |
| Doe | Jane | 1 | 28 | \$325 |
| Brown | Scott | 3 | 41 | \$265 |
| Howard | Shemp | 4 | 48 | \$359 |
| Taylor | Tom | 2 | 22 | \$250 |

- **Samples / Data Points / Instances (Rows):** Individual observations representing one entity or event (e.g., each person row above; $n = 5$ samples).
- **Features / Attributes / Dimensions (Columns):** Measurable input properties describing each sample (e.g., `City`, `Age`, `Salary`; $d$ features).
- **Labeled Data ($\mathbf{X}, \mathbf{y}$):** Every sample is paired with a known ground-truth category, class, or numerical target value (used in **Supervised Learning**).
- **Unlabeled Data ($\mathbf{X}$ only):** Raw input features without any predefined target labels or categories (used in **Unsupervised Learning**).

## 1.2 The Six-Stage Iterative Machine Learning Workflow

![The Machine Learning Workflow & Data Splitting Architecture](Images/ml_workflow_and_splits.png)

1. **Define the Problem:** Specify what the system should predict or discover, and frame it as classification, regression, clustering, or association discovery.
2. **Collect Data:** Gather relevant, representative datasets while auditing sample size, coverage, and source quality.
3. **Prepare Data:** Clean missing values/outliers, encode categorical attributes, scale numeric features, engineer domain predictors, and split the dataset.
4. **Train a Model:** Select an appropriate algorithm family and fit its internal parameters on the training split.
5. **Evaluate Performance:** Benchmark generalization on unseen validation data, tune hyperparameters, and compare candidate models.
6. **Deploy & Monitor:** Serve predictions in production (e.g., fraud scoring APIs, recommendation feeds), monitor for **data/concept drift**, and retrain when accuracy degrades.

> [!tip] Engineering Reality: Where Time Actually Goes
> In production ML engineering (such as Netflix recommendation pipelines or Stripe fraud detection), **Stages 2 and 3 (Data Collection & Preparation)** consume roughly 70–80% of project effort. Moreover, Stage 5 (Evaluation) frequently loops back to Stage 3 when error analysis reveals noisy features or data leakage.

## 1.3 Training, Validation, and Test Partitions

Evaluating a model on the exact data it memorized gives an artificially optimistic score. Datasets are partitioned into three strictly isolated subsets:

| Partition | Typical Share | Purpose & Mechanics | Updates Model Weights? |
| :--- | :---: | :--- | :---: |
| **Training Set** | $\sim 65\%$ | Used directly by the learning algorithm to fit internal parameters/weights and learn feature-to-target mappings. | **Yes** |
| **Validation Set** | $\sim 15\text{–}20\%$ | Used iteratively during development to tune **hyperparameters** (e.g., $K$ in KNN, tree depth) and select between candidate models. | **No** (guides design only) |
| **Test Set** | $\sim 15\text{–}20\%$ | Held out completely until all training and tuning are finished; simulates real-world unseen data for an unbiased generalization estimate. | **No** (single final audit) |

> [!warning] Preventing Test Set Leakage
> Never tune hyperparameters, pick features, or compute scaling statistics (`StandardScaler` mean/variance) across the combined dataset before splitting. Fitting scalers or making modeling choices using the **Test Set** leaks future information and invalidates your generalization metrics.

---

# 2. The Four Core Machine Learning Paradigms

Machine learning algorithms fall into four broad paradigms depending on the availability of ground-truth supervision signals:

| Paradigm | Input Data | Feedback Signal | Primary Objective | Representative Use Cases |
| :--- | :--- | :--- | :--- | :--- |
| **Supervised Learning** | Labeled $(\mathbf{x}_i, y_i)$ | Ground-truth labels $y_i$ | Learn mapping $f: \mathbf{X} \to y$ to predict unseen targets | Spam filtering, house price forecasting, disease diagnosis |
| **Unsupervised Learning** | Unlabeled $(\mathbf{x}_i)$ | Similarity / density / variance | Discover latent groups, associations, or compact representations | Customer segmentation, anomaly detection, topic modeling |
| **Semi-Supervised Learning** | Small labeled + large unlabeled pool | Partial labels + structure propagation | Propagate scarce labels across massive unlabeled datasets | Labeling 100 medical scans and propagating across 10,000 |
| **Reinforcement Learning (RL)** | Environment states $s_t$ | Scalar rewards $r_t$ via trial & error | Learn a policy $\pi(a \mid s)$ maximizing cumulative long-term reward | Game-playing agents (AlphaGo), robotics control, autonomous routing |

## 2.1 Decision Matrix: Choosing the Right Learning Approach

| Your Problem Situation | Recommended Paradigm | Specific Task Type | Example Scenario |
| :--- | :--- | :--- | :--- |
| Labeled data, **categorical** target | Supervised Learning | **Classification** | Will this telecom customer churn (`Yes` / `No`)? |
| Labeled data, **continuous numeric** target | Supervised Learning | **Regression** | What price (LKR) will an apartment sell for? |
| No labels, seeking **natural groupings** | Unsupervised Learning | **Clustering** | Segment retail shoppers by purchasing behavior |
| No labels, seeking **"if-then" co-occurrence** | Unsupervised Learning | **Association Rules** | Which grocery items are frequently bought together? |
| Too many correlated features ($d \gg 1$) | Unsupervised Learning | **Dimensionality Reduction** | Compress 100 sensor features to 2 components for plotting |
| Few labeled samples, abundant unlabeled data | Semi-Supervised Learning | **Label Propagation** | Classify 10,000 web documents using 100 tagged examples |

---

# 3. Supervised Learning: Mechanics, Generalization & Tasks

In **Supervised Learning**, every training instance consists of an input feature vector $\mathbf{x}_i$ and a known correct output label $y_i$. The algorithm iteratively adjusts its parameters $\theta$ to minimize prediction error between $\hat{y}_i = f_\theta(\mathbf{x}_i)$ and $y_i$.

## 3.1 The Six-Step Supervised Learning Loop

1. **Collect** a representative labeled dataset $(\mathbf{X}, \mathbf{y})$.
2. **Split** the dataset into training, validation, and testing partitions.
3. **Train** the candidate model on the training set.
4. **Validate & Tune** hyperparameters, features, or algorithm choice on the validation set; repeat Steps 3–4 until validation performance stabilizes.
5. **Test** the locked final model once on the held-out test set.
6. **Infer** on live, unseen production inputs (e.g., credit risk scoring, medical triage).

## 3.2 Underfitting, Overfitting & The Bias-Variance Trade-off

A model's true success is measured not by how well it memorizes training examples, but by how accurately it **generalizes** to unseen test data.

![Generalization Diagnostics: Underfitting vs Overfitting](Images/bias_variance_underfitting_overfitting.png)

- **Underfitting (High Bias):** The model is overly rigid/simple (e.g., fitting a straight line to sinusoidal data) and fails to capture the underlying signal, yielding **high training error and high test error**.
- **Well-Fitted (Optimal Complexity):** The model balances flexibility and restraint, capturing the true structural pattern while ignoring random noise, achieving **low test error**.
- **Overfitting (High Variance):** The model is excessively complex relative to the dataset size, memorizing random fluctuations and noise in the training data. It achieves **near-zero training error** but suffers **high test error** (a large generalization gap).

> [!important] The Optimization Sweet Spot
> As model complexity increases, **training error decreases monotonically**, whereas **test error follows a U-shaped curve**. The optimal model sits at the minimum of the test/validation error curve—right before variance explodes.

| Diagnostic Aspect | Underfitting (High Bias) | Overfitting (High Variance) |
| :--- | :--- | :--- |
| **Observable Signs** | Poor accuracy on **both** training and test sets; fails to learn obvious trends. | Near-perfect score on training data, **sharp drop** on validation/test data. |
| **Root Cause** | Hypothesis class too restrictive, insufficient features, or over-regularization. | Too many parameters/features for the sample size, noisy labels, or unpruned trees. |
| **Remediation Playbook** | 1. Switch to a more flexible model family.<br>2. Engineer richer domain features.<br>3. Train longer / reduce regularization penalty ($\lambda$). | 1. Collect more labeled training data.<br>2. Simplify the model (e.g., prune decision tree depth).<br>3. Apply **regularization** (L1/L2) & **$k$-fold cross-validation**. |

## 3.3 Supervised Task Categories & Algorithm Landscape

- **Classification (Discrete / Categorical Output):** Predicts which predefined category an input belongs to (e.g., *Spam vs. Not Spam*, *Pass vs. Fail*, *Disease Positive vs. Negative*).
- **Regression (Continuous / Numerical Output):** Predicts a continuous scalar quantity $y \in \mathbb{R}$ by estimating functional relationships among predictors (e.g., *housing prices* from square footage and bedrooms, *quarterly sales revenue*).

```python
# Conceptual contrast in scikit-learn: Classification vs. Regression
from sklearn.tree import DecisionTreeClassifier, DecisionTreeRegressor

# 1. Classification: Discrete class labels (0 = Fail, 1 = Pass)
clf = DecisionTreeClassifier(max_depth=4, random_state=42)

# 2. Regression: Continuous numeric scores (e.g., 0.0 to 100.0 marks)
reg = DecisionTreeRegressor(max_depth=4, random_state=42)
```

- **Algorithms for Classification & Regression:** Decision Trees, Support Vector Machines (SVM / SVR), Random Forests, Neural Networks, Naive Bayes (classification), $K$-Nearest Neighbors (KNN), and Linear Regression (regression).

---

# 4. Unsupervised Learning: Discovering Latent Structure

In **Unsupervised Learning**, no ground-truth target labels exist ($y$ is absent). All columns serve as input features $\mathbf{X}$, and the algorithm automatically surfaces hidden similarities, clusters, association rules, or lower-dimensional manifolds.

## 4.1 Five-Step Unsupervised Execution Flow

1. **Ingest** raw, unlabeled data $\mathbf{X}$ (and scale features if distance-based).
2. **Select** an unsupervised algorithm aligned with the structural goal.
3. **Compute** pairwise similarities, distances, co-occurrences, or covariance matrices.
4. **Form** clusters, rules, or compressed projections automatically.
5. **Interpret** and validate the discovered patterns with domain experts.

## 4.2 Major Unsupervised Techniques & Production Use Cases

| Technique | Core Mechanism | Classic Algorithms | Industry Applications |
| :--- | :--- | :--- | :--- |
| **Clustering** | Partitions unlabeled points into cohesive groups based on intra-cluster similarity / distance. | $K$-Means Clustering, Hierarchical Clustering, Affinity Propagation | Customer segmentation in marketing, image/text clustering, anomaly detection |
| **Association Rule Mining** | Extracts probabilistic `"IF {item A} -> THEN {item B}"` co-occurrence rules in transactional baskets. | Apriori Algorithm, FP-Growth | E-commerce recommendation systems ("Customers who bought X also bought Y"), retail shelf placement |
| **Dimensionality Reduction** | Compresses $d$ correlated features into $k \ll d$ orthogonal components while preserving maximal variance. | Principal Component Analysis (PCA) | High-dimensional visualization, noise filtering, accelerating downstream ML training |

---

# 5. Worked Lecture Activities & Diagnostic Practice

## 5.1 Activity 01: Student Performance Prediction

Given the following dataset of 5 students:

| Student | Hours Studied | Attendance (%) | Assignment Avg | Final Result |
| :---: | :---: | :---: | :---: | :---: |
| S1 | 2 | 60 | 55 | **Fail** |
| S2 | 4 | 70 | 65 | **Pass** |
| S3 | 6 | 85 | 75 | **Pass** |
| S4 | 1 | 50 | 40 | **Fail** |
| S5 | 5 | 80 | 70 | **Pass** |

1. **Input Features ($\mathbf{x}$) and Label ($y$):**
   - **Input Features ($\mathbf{x}$):** `Hours Studied`, `Attendance (%)`, and `Assignment Avg` (`Student` is an identifier column excluded from modeling).
   - **Target Label ($y$):** `Final Result` (`Pass` or `Fail`).
2. **Problem Classification & Justification:** This is a **Supervised Binary Classification** problem because the dataset supplies labeled ground-truth outcomes (`Final Result`), and those outcomes take **two discrete, mutually exclusive categorical values** (`Pass`, `Fail`) rather than a continuous numerical score.

## 5.2 Activity 02: Customer Spending Analysis

Given the following dataset of 6 customers:

| Customer ID | Age | Monthly Spending (LKR) |
| :---: | :---: | :---: |
| C1 | 22 | 5,000 |
| C2 | 45 | 40,000 |
| C3 | 25 | 6,000 |
| C4 | 50 | 45,000 |
| C5 | 23 | 7,000 |
| C6 | 48 | 42,000 |

1. **Presence of Labeled Output Values:** **No.** There is no explicit target/outcome column (such as `Customer Tier` or `Will Churn`). Both `Age` and `Monthly Spending (LKR)` describe customer attributes rather than a predefined ground-truth prediction label (unless spending itself were explicitly designated as a regression target).
2. **Suitable Learning Paradigm:** **Unsupervised Learning (Clustering)**—specifically $K$-Means with $K=2$. Examining the coordinates reveals two natural customer segments without any labels: a younger, lower-spending group ($\text{Age } 22\text{–}25$, spending $5\text{k–}7\text{k LKR}$) and an older, high-spending group ($\text{Age } 45\text{–}50$, spending $40\text{k–}45\text{k LKR}$).

## 5.3 Activity 03: Scenario Classification Matrix

| # | Scenario | Paradigm | Task Type | Justification |
| :---: | :--- | :--- | :--- | :--- |
| **1** | Predict tomorrow's rainfall (mm) from past weather data | **Supervised** | **Regression** | Historical weather observations have known continuous numeric rainfall labels ($\text{mm} \in \mathbb{R}_{\ge 0}$). |
| **2** | Group news articles into topics without predefined categories | **Unsupervised** | **Clustering** (Topic Modeling) | No predefined category labels exist; articles are grouped purely by textual similarity. |
| **3** | Decide whether a bank transaction is fraudulent using past labeled cases | **Supervised** | **Binary Classification** | Past transactions carry explicit labels (`Fraud` / `Legitimate`), and output is categorical. |
| **4** | Find which products are frequently bought together | **Unsupervised** | **Association Rule Mining** | Discovers latent `"if-then"` co-occurrence rules across unlabeled checkout baskets. |

---

# Lecture Notes
![[IS2210 - 04. Machine Learning Basics.pdf]]
