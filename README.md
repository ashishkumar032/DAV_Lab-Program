# Data Analytics and Visualization (DAV) Lab Programs

This repository contains eleven Jupyter Notebook experiments covering foundational Python data analysis, preprocessing, visualization, supervised learning, and clustering.

## Experiments

### 1. NumPy and Pandas Basics ([`Experiment-01.ipynb`](Experiment-01.ipynb))
Covers:
- Creating and modifying NumPy arrays
- Array arithmetic and filtering
- Creating a Pandas DataFrame
- Selecting columns, rows, and slices

### 2. Exploratory Data Analysis ([`Experiment-02.ipynb`](Experiment-02.ipynb))
Creates a sample dataset and explores it by:
- Viewing rows, dataset dimensions, and column types
- Computing descriptive statistics
- Counting missing values
- Finding and removing duplicate rows

### 3. Data Visualization ([`Experiment-03.ipynb`](Experiment-03.ipynb))
Creates a sample dataset and visualizes it with:
- Histograms
- Box plots
- Scatter plots
- Pair plots
- Correlation heatmaps

### 4. Data Preprocessing, Imputation, and Encoding ([`Experiment-04.ipynb`](Experiment-04.ipynb))
Covers:
- Creating a sample student dataset with missing values and categorical columns
- Checking missing value counts (`isnull().sum()`)
- Imputing missing values with mean, median, and forward fill (`ffill()`)
- Encoding categorical columns (`Gender`, `Result`) using `.map()`

### 5. Outlier Detection and Treatment ([`Experiment-05.ipynb`](Experiment-05.ipynb))
Covers:
- Detecting outliers using the Interquartile Range (IQR) method (`Q1`, `Q3`, `IQR`, lower/upper bounds)
- Plotting box plots with annotated IQR outliers and limit lines
- Treating IQR outliers using conditional replacement (`np.where`) and `.clip()`
- Detecting outliers using Z-scores (`scipy.stats.zscore` and 3-sigma limits) and capping with `.clip()`

### 6. Feature Engineering, Scaling, and PCA ([`Experiment-06.ipynb`](Experiment-06.ipynb))
Covers:
- Feature normalization with `MinMaxScaler` and standardization with `StandardScaler`
- Computing the covariance matrix on standardized data (`np.cov`)
- Eigenvalue and eigenvector decomposition (`np.linalg.eig`) and explained variance ratios
- Projecting data onto the top two principal components (`PC1`, `PC2`)

### 7. Linear Regression — Simple and Multiple ([`Experiment-07.ipynb`](Experiment-07.ipynb))
Covers:
- Training a Simple Linear Regression model (`Study Hours` vs `Marks`), predicting on new input, and plotting the regression line
- Training a Multiple Linear Regression model (`StudyHours` and `Attendance` -> `Marks`) and displaying the regression equation
- Evaluating models using R², MSE, and RMSE
- Visualizing actual vs predicted marks, residuals, and a 3D regression plane

### 8. Logistic Regression — Binary Classification ([`Experiment-08.ipynb`](Experiment-08.ipynb))
Covers:
- Stratified train/test splitting on student `Study_Hours` and `Result` (`Pass`/`Fail`)
- Training a `LogisticRegression` model and inspecting learned parameters and class probabilities
- Plotting the logistic probability curve with a `0.5` decision threshold
- Evaluating with accuracy, confusion matrix heatmap, precision, recall, F1-score, and classification report

### 9. Decision Tree Classification ([`Experiment-09.ipynb`](Experiment-09.ipynb))
Covers:
- Stratified train/test splitting on `Study_Hours` and `Attendance` (`Pass`/`Fail`)
- Training a `DecisionTreeClassifier` (`criterion="gini"`, `max_depth=2`)
- Visualizing the fitted tree with `plot_tree`
- Evaluating with accuracy, confusion matrix heatmap, classification report, and new sample prediction

### 10. Agglomerative Hierarchical Clustering ([`Experiment-10.ipynb`](Experiment-10.ipynb))
Covers:
- Visualizing step-by-step agglomerative cluster merging phases with cluster ellipses
- Constructing the hierarchical linkage matrix
- Plotting a dendrogram (`scipy.cluster.hierarchy.dendrogram`) with a cut-off distance threshold

### 11. K-Means Clustering — Random Initialization ([`Experiment-11.ipynb`](Experiment-11.ipynb))
Covers:
- Clustering `StudyHours` and `Marks` using `KMeans` with `init='random'`
- Inspecting cluster assignments and centroids and plotting clusters with enclosing circles
- Calculating WCSS (`inertia_`) across `K = 1` to `6` and plotting the Elbow Method graph

## Running the Notebooks
1. Clone or download this repository.
2. Open the notebooks in Jupyter Notebook, JupyterLab, or Google Colab.
3. Run the cells from top to bottom.
