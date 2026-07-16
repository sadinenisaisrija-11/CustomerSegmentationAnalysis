# CustomerSegmentationAnalysis
# Customer Segmentation Analysis using K-Means Clustering

## 📌 Project Overview

This project focuses on customer segmentation for an e-commerce business using **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering**. The objective is to group customers based on their purchasing behavior, enabling businesses to design personalized marketing strategies, improve customer retention, and increase revenue.

---

## 🎯 Objective

- Analyze customer purchasing behavior.
- Perform RFM analysis to extract customer insights.
- Apply K-Means clustering to segment customers into meaningful groups.
- Visualize customer clusters.
- Provide marketing recommendations for each customer segment.

---

## 📂 Dataset

**Dataset:** Online Retail Dataset

The dataset contains transactional data of an online retail store, including:

- Invoice Number
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 📊 Project Workflow

### 1. Data Loading
- Imported the Online Retail dataset.
- Explored the dataset using `head()`, `info()`, and `describe()`.

### 2. Data Cleaning
- Removed missing values.
- Removed cancelled orders.
- Removed invalid quantities and prices.
- Created the **TotalAmount** feature.

### 3. Feature Engineering
Performed **RFM Analysis**:

- **Recency** – Days since the customer's last purchase.
- **Frequency** – Number of purchases made.
- **Monetary** – Total amount spent by the customer.

### 4. Data Standardization
- Standardized the RFM features using **StandardScaler**.

### 5. Customer Segmentation
- Applied the **Elbow Method** to determine the optimal number of clusters.
- Performed **K-Means Clustering** on the standardized RFM data.

### 6. Data Visualization
Generated visualizations including:

- Elbow Method Graph
- Recency vs Monetary Scatter Plot
- Frequency vs Monetary Scatter Plot
- Number of Customers per Cluster

### 7. Cluster Profiling
Calculated the average RFM values for each cluster to understand customer behavior.

---


## 📈 Results

The K-Means algorithm successfully segmented customers into distinct groups based on their purchasing behavior.

Example customer segments include:

- Loyal Customers
- High-Value Customers
- New Customers
- At-Risk Customers

These segments help businesses create personalized marketing campaigns.

### Elbow Method
<img width="988" height="605" alt="image" src="https://github.com/user-attachments/assets/393b94eb-fedc-4d17-afb4-6dd7f93ef55d" />


### Recency vs Monetary
<img width="1082" height="682" alt="image" src="https://github.com/user-attachments/assets/44b5be40-00b6-4852-a833-4425b5b22c93" />


### Frequency vs Monetary
<img width="992" height="677" alt="image" src="https://github.com/user-attachments/assets/d7b5be93-9528-4062-83ce-7ef72d6930b4" />


### Customers per Cluster
<img width="1012" height="608" alt="image" src="https://github.com/user-attachments/assets/695cb9a9-99d9-4fb5-a9ed-45017966008a" />

### Silhouette Score
<img width="661" height="252" alt="image" src="https://github.com/user-attachments/assets/ea70e15b-da70-4552-9f69-96ff119c701b" />

## 💡 Marketing Recommendations

### Loyal Customers
- Reward with loyalty programs.
- Offer exclusive discounts.
- Provide early access to new products.

### High-Value Customers
- Recommend premium products.
- Offer personalized promotions.
- Encourage cross-selling and upselling.

### New Customers
- Send welcome offers.
- Recommend popular products.
- Build engagement through email campaigns.

### At-Risk Customers
- Provide win-back discounts.
- Send reminder emails.
- Offer personalized incentives to return.

## 💡 Marketing Recommendations

### Loyal Customers
- Reward with loyalty programs.
- Offer exclusive discounts.
- Provide early access to new products.

### High-Value Customers
- Recommend premium products.
- Offer personalized promotions.
- Encourage cross-selling and upselling.

### New Customers
- Send welcome offers.
- Recommend popular products.
- Build engagement through email campaigns.

### At-Risk Customers
- Provide win-back discounts.
- Send reminder emails.
- Offer personalized incentives to return.

---

## 📁 Project Structure

```
Customer-Segmentation-Analysis/
│
├── data/
│   └── OnlineRetail.csv
│
├── images/
│
├── Customer_Segmentation.ipynb
│
├── Customer_Clusters.csv
│
├── requirements.txt
│
└── README.md
```

---

## 🚀 How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/customer-segmentation-analysis.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run all notebook cells.

---

## 📌 Future Improvements

- Compare K-Means with Hierarchical Clustering and DBSCAN.
- Build an interactive dashboard using Streamlit or Power BI.
- Automate customer segmentation for new incoming data.
- Deploy the project as a web application.
