# Wine Segmentation: PCA & K-Means Clustering

This project explores the use of **Principal Component Analysis (PCA)** for dimensionality reduction and **K-Means Clustering** for unsupervised pattern recognition. Using a chemical analysis of wines grown in the same region in Italy, the model identifies underlying structures to group different cultivars.

## 📁 Project Structure

* `PCA.ipynb`: Jupyter Notebook containing data scaling, PCA implementation, and clustering evaluation.
* `wine.csv`: Dataset containing 178 observations with 13 chemical attributes (Alcohol, Malic acid, Magnesium, etc.) and a 'Type' label for validation.

## 📊 Methodology

### 1. Data Preprocessing
* **Standardization**: Since PCA is variance-dependent, the data was scaled using `StandardScaler` to ensure all chemical features contribute equally to the analysis.

### 2. Principal Component Analysis (PCA)
* Reduced the 13-dimensional feature space into principal components.
* Analyzed the **Explained Variance Ratio** to determine how many components are needed to retain the majority of the data's information.

Conclusion:

PCA helps simplify complex datasets.
Clustering works better when data is less noisy.
Use PCA when dataset has many correlated features.
Use original data when you want full information and better interpretation.

## 🚀 Key Insights

* **Noise Reduction**: PCA successfully filtered out noise and redundant features, often leading to more distinct cluster separation.
* **Visualization**: Reduced the dataset to 2D/3D components, allowing for clear visual interpretation of wine segments that were previously hidden in 13 dimensions.
* **Performance**: Compared clustering metrics between original and PCA data to demonstrate the efficiency of dimensionality reduction.

## 🛠️ Requirements

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
