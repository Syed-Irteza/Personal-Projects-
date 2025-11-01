# Walmart Sales Data Analysis and Forecasting

## 📌 Purpose of the Project

This project analyzes Walmart’s **weekly sales data (2010–2012)** to uncover trends, patterns, and factors affecting performance.  
The primary objectives are:

- To identify **seasonal trends** and set **data-driven quarterly targets**.  
- To analyze **store-level performance** and determine top/bottom performers.  
- To evaluate the **impact of holidays and economic factors** (like CPI, Unemployment).  
- To **forecast sales** using time series analysis and develop **cluster-based strategies** for stores.

---

## 📁 Folder Structure

```
Walmart-Sales-Data-Analysis-and-Forecasting/
│
├── 📂 data/                      
│   └── Walmart_Data_Analysis_and_Forcasting.csv
│
├── 📂 scripts/                 
│   └── walmart_data_analysis_and_forcasting.py
│
├── 📂 reports/                   
│   ├── Walmart_Sales_Data_Report.pdf
│   └── Walmart_Sales_Data_Insights.docx
│
├── 📂 images/                    
│   ├── Seasonal_Trends.png
│   ├── Store_Performance_Boxplot.png
│   ├── Correlation_Heatmap.png
│   ├── Cluster_Profiles.png
│
├── README.md                    
├── .gitignore                   
```

---

## 📌 Steps to Use This Project

1. Clone the repository:
```bash
git clone https://github.com/your-username/Walmart-Sales-Data-Analysis-and-Forecasting.git
```

2. Navigate to the project folder:
```bash
cd Walmart-Sales-Data-Analysis-and-Forecasting
```

3. Upload or open the notebook/script in Google Colab or Jupyter Notebook:
```bash
walmart_data_analysis_and_forcasting.py
```

4. Run all cells or code sections sequentially to reproduce the analysis.

---

## 🔍 Analysis Performed

1. **Data Cleaning & Preparation**
   - Checked for missing values, duplicates, and data consistency.
   - Converted date columns, and added time-based features (Month, Quarter, Year).

2. **Sales Trends & Seasonality**
   - Monthly and quarterly trend analysis.
   - Identification of holiday season spikes and anomalies (e.g., 2012 Q4 drop).

3. **Store Performance Analysis**
   - Ranking stores by total and average weekly sales.
   - Boxplot visualizations for performance variance.

4. **Holiday Impact Analysis**
   - T-tests confirming ~24% higher sales in holiday weeks.
   - Identification of Thanksgiving and Christmas as peak drivers.

5. **Economic Correlation Analysis**
   - CPI and Unemployment correlation with sales.
   - Weak influence of Fuel Price and Temperature.

6. **Time Series Analysis**
   - Seasonal decomposition (trend, seasonality, residuals).
   - Stationarity testing (ADF test).

7. **Store Clustering**
   - K-Means clustering of stores based on performance and local economics.
   - Profiling of High, Medium, and Low performing clusters.

---

## 📌 Results

The project reveals key insights for **strategic business decision-making**:

- **Seasonality:** Q4 sales ~60% higher than other quarters.  
- **Holiday Effect:** ~24% uplift during holidays (Thanksgiving, Christmas).  
- **Economic Factors:** Unemployment negatively impacts sales; CPI has mild positive correlation.  
- **Store Clustering:**  
  - **Cluster 2:** High-performing, affluent areas → test premium products.  
  - **Cluster 0:** Average performers → apply best practices from Cluster 2.  
  - **Cluster 1:** Struggling regions → focus on essentials and discounting.  
- **Forecasting:** Strong and predictable annual patterns suitable for ARIMA/Prophet models.

---

## 📊 Technologies Used

- **Python:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Statsmodels, SciPy  
- **Google Colab / Jupyter Notebook**  
- **Data Visualization:** Line charts, heatmaps, boxplots, cluster plots  
- **Statistical Analysis:** Correlation, T-tests, Time Series Decomposition, K-Means Clustering  

---

## 📈 Business Impact

This analysis empowers Walmart to:
- Optimize **marketing and inventory** budgets by season.
- Benchmark and uplift **store-level performance**.
- Implement **data-driven pricing and promotional strategies**.
- Enhance **forecast accuracy** and **operational efficiency** through clustering.
