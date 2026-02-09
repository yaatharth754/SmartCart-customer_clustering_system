# SmartCart Customer Segmentation

## 📌 Project Overview
This project involves performing **Customer Segmentation** using unsupervised machine learning techniques. By analyzing the "SmartCart" customer dataset, we identify distinct groups of customers based on their demographics, purchasing power, and behavioral patterns. These insights enable data-driven decisions for targeted marketing and customer relationship management (CRM).

## 🚀 Key Features
* **Data Cleaning:** Handling missing values (e.g., imputing Income) and inconsistent data types.
* **Feature Engineering:**
    * Transformation of birth year to `Age`.
    * Calculation of `Customer_Tenure_Days`.
    * Aggregation of spending categories into `Total_Spending`.
    * Simplification of categorical variables (Education, Marital Status).
* **Exploratory Data Analysis (EDA):** Visualizing distributions and correlations using Seaborn and Matplotlib.
* **Clustering Analysis:** Grouping customers using K-Means Clustering.
* **Optimization:** Using the Elbow Method and `KneeLocator` to find the optimal number of clusters.

## 🛠️ Technologies Used
* **Python 3.x**
* **Pandas** (Data manipulation)
* **NumPy** (Numerical computations)
* **Seaborn & Matplotlib** (Data visualization)
* **Scikit-learn** (K-Means Clustering)
* **Kneed** (Knee point detection for clustering)

## 📂 Dataset
The project uses the `smartcart_customers.csv` dataset, which includes attributes such as:
* **Demographics:** Year_Birth, Education, Marital_Status, Income.
* **Behavior:** Recency (days since last purchase), MntWines, MntGoldProds, etc.
* **Engagement:** NumWebVisitsMonth, NumWebPurchases, NumStorePurchases.

## ⚙️ Installation & Usage

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd smartcart-segmentation
    ```

2.  **Install dependencies:**
    ```bash
    pip install pandas numpy seaborn matplotlib scikit-learn kneed
    ```

3.  **Run the Notebook:**
    Open the Jupyter Notebook to run the analysis:
    ```bash
    jupyter notebook smartcart.ipynb
    ```

## 📊 Methodology
1.  **Preprocessing:** The dataset is cleaned to remove null values and irrelevant features (e.g., `ID`, `Dt_Customer` after extraction).
2.  **Elbow Method:** We iterate through a range of cluster numbers ($k$) and calculate the Within-Cluster Sum of Squares (WCSS).
3.  **K-Means Training:** The model is trained with the optimal $k$ found using the `KneeLocator`.
4.  **Analysis:** The resulting clusters are analyzed to determine the characteristics of each customer segment (e.g., "High Spenders," "Budget Shoppers").


