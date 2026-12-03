# Red Wine Quality Analysis: K-Means Clustering and Linear Regression

**Student:** Olayinka Awoyera\
**Student Number:** 25023335

## Project overview

This project analyses the physicochemical properties of red wine and
their relationship with wine quality ratings. It uses exploratory data
analysis (EDA), a simple linear fit, K-means clustering and multiple
linear regression.

The analysis is based on the Red Wine Quality dataset and is implemented
in a Jupyter Notebook.

## Objectives

-   Explore the distribution of red wine quality scores and the
    relationships between numerical variables.
-   Examine the association between alcohol content and wine quality
    using a fitted linear model.
-   Group wines using K-means clustering based on selected chemical
    measurements.
-   Predict wine quality using multiple linear regression and evaluate
    test-set performance.

## Dataset

The notebook expects a CSV file named `winequality-red.csv`. It contains
**1,599 observations** and **12 numerical variables**: 11
physicochemical measurements and one quality score.

The notebook checks data types, missing values, duplicate rows and
numerical ranges. It identifies **no missing values** and **240
duplicate rows**. These repeated rows are retained in the analysis.

### Important: dataset file path

The notebook currently loads the dataset from:

``` python
wine_data = pd.read_csv("~/downloads/archive/winequality-red.csv")
```

This is a local file path and may not work on another computer. Download
the dataset and change the path in the notebook to the location where
`winequality-red.csv` is stored. For example, if the CSV is in the
project root and the notebook is run from the `notebooks` folder:

``` python
wine_data = pd.read_csv("../winequality-red.csv")
```

Adjust the relative path if your folder structure is different.

## Methods

### 1. Exploratory data analysis

-   Descriptive statistics and checks for missing values, duplicates and
    numerical ranges.
-   A bar chart to show the frequency of each quality score.
-   A scatter plot of alcohol content against quality, with a fitted
    linear line, binned means with standard errors, a 95% confidence
    band and a 95% prediction interval.
-   A Pearson correlation heatmap to compare relationships between
    numerical variables. The heatmap displays correlation coefficients
    from -1 to +1; it does not apply `StandardScaler` to the original
    variables.

### 2. Alcohol-only linear fit

A linear function is fitted to alcohol content and quality using
`scipy.optimize.curve_fit`.

Reported results:

  Measure                                              Result
  --------------------- -------------------------------------
  Pearson correlation                                   0.476
  Fitted equation         Quality = 0.3608 × Alcohol + 1.8750
  R²                                                    0.227
  RMSE                                                  0.710

Alcohol content alone explains approximately 22.7% of the variation in
quality in this fitted analysis. The relationship is an association and
does not demonstrate causation.

### 3. K-means clustering

K-means uses three features: `alcohol`, `volatile acidity` and
`sulphates`. The quality score is excluded from clustering so that the
resulting groups can be compared with quality afterwards.

-   The data is split into 80% training observations (1,279) and 20%
    held-out observations (320), using `random_state=42`.
-   `StandardScaler` is fitted on the training features and then applied
    to the held-out features.
-   Candidate solutions from K = 2 to K = 8 are compared using
    within-cluster sum of squares (elbow method) and silhouette scores.
-   K = 3 is selected because it has the highest silhouette score among
    the tested values: **0.3361**.

The notebook also visualises cluster centres, held-out cluster
assignments and feature distributions across the training clusters.

### 4. Multiple linear regression

A `LinearRegression` model uses all 11 physicochemical measurements to
predict quality. The `cluster` column is excluded. The data is split
80:20 with `random_state=42`. `StandardScaler` is fitted only on the
training data to avoid data leakage.

Test-set results:

  Metric                             Result
  -------------------------------- --------
  Mean Absolute Error (MAE)           0.504
  Mean Squared Error (MSE)            0.390
  Root Mean Squared Error (RMSE)      0.625
  R²                                  0.403

The multiple regression model explains approximately 40.3% of the
variation in test-set quality scores.

## Visualisations

The notebook saves the following figures to `../plots/` (relative to the
notebook's working directory):

-   `quality_distribution.png` --- distribution of wine quality scores.
-   `Alcohol_quality_fit.png` --- alcohol versus quality, fitted line
    and uncertainty intervals.
-   `Correlation_heatmap.png` --- correlation matrix of numerical
    measurements.
-   `Cluster_selection.png` --- elbow and silhouette analysis.
-   `kmeans_clusters_centres.png` --- training clusters and cluster
    centres.
-   `Cluster_predictions.png` --- predicted cluster membership of
    held-out wines.
-   `Cluster_profile.png` --- boxplots of alcohol, volatile acidity,
    sulphates and quality by training cluster.
-   `Regression_performance.png` --- actual versus predicted quality for
    the multiple regression model.
-   `Fitting_predictions.png` --- alcohol-only fitted quality
    predictions with 95% prediction intervals.

Ensure that the `plots` directory exists at the expected location before
running the notebook, or create it first. The notebook uses relative
paths when saving figures.

## Requirements

The notebook uses:

-   Python 3
-   Jupyter Notebook
-   pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   SciPy
-   scikit-learn

Install the packages in a notebook cell or terminal:

``` bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

## Running the notebook

1.  Download or clone this repository.
2.  Download `winequality-red.csv` and place it in the project, or
    update the CSV path in the notebook.
3.  Open the notebook in Jupyter.
4.  Check that the working directory and `../plots/` output path are
    correct.
5.  Run the notebook cells in order.

## Limitations

-   The 240 duplicate rows are retained and may give repeated chemical
    profiles greater influence.
-   Quality scores are concentrated around 5 and 6, with relatively few
    observations at the extremes.
-   The selected K-means solution has a silhouette score of 0.3361,
    indicating only moderate cluster separation and some overlap.
-   The multiple linear regression model does not explain all variation
    in wine quality and may not capture nonlinear relationships.
-   Alcohol-quality correlation and regression results describe
    statistical associations, not causal effects.

## References

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009).
"Modeling wine preferences by data mining from physicochemical
properties." *Decision Support Systems*, 47(4), pp. 547--553.

Cortez, P., Cerdeira, A., Almeida, F., Matos, T. and Reis, J. (2009).
*Wine Quality Dataset*. UCI Machine Learning Repository.
https://doi.org/10.24432/C56S3T
