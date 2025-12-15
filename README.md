# 📈 Outlier Detection and Handling using Z-Score Capping

This project provides a foundational Jupyter Notebook demonstrating a critical step in data preprocessing: the detection and mitigation of outliers in datasets that follow a **Normal (Gaussian) Distribution** or a distribution close to it. It specifically implements the **Z-Score Method** combined with a **Capping** (Winsorization) strategy.

---

## 🎯 Project Goals

The objective is to implement a robust method for outlier management on a numerical feature named **`dead`**, covering:

1.  **Outlier Detection:** Calculate the Z-Score for the target column to identify data points that lie beyond a specified standard deviation threshold.
2.  **Statistical Analysis:** Use descriptive statistics to compare the data distribution before and after outlier treatment.
3.  **Outlier Handling (Capping):** Implement a method to replace the extreme outlier values with the boundary values determined by the Z-Score threshold.

## 🗃️ Dataset Used

The notebook is designed to work with a dataset that contains a numerical column named **`dead`** (which is the focus of outlier detection).

## ⚙️ Technology Stack and Dependencies

The project relies on standard Python libraries for data science and statistical analysis:

| Library | Role |
| :--- | :--- |
| **`pandas` & `numpy`** | Essential for data loading, manipulation, and vectorized mathematical operations (like calculating mean, standard deviation, and applying conditional logic). |
| **`seaborn` & `matplotlib`** | Used for data visualization, particularly for plotting distributions (implied). |

### Installation
```bash
pip install pandas numpy seaborn matplotlib

```bash
pip install pandas numpy seaborn matplotlib
