**Bank Customer Churn Analysis**



## Project Overview

This project analyzes customer data to identify patterns and factors contributing to customer churn. Leveraging exploratory data analysis and statistical techniques, it provides data-driven insights to help businesses improve customer retention strategies and reduce churn rates.

---

## Objectives

- Analyze customer behavior and churn patterns
- Identify key factors influencing customer churn
- Build insights for strategic business decision-making
- Create interactive visualizations and dashboards for stakeholder communication

---

## Tools & Technologies

- **Python Libraries:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Data Visualization:** Power BI
- **Environment:** Google Colab, Jupyter Notebook

---

## Project Structure

```
Bank-Churn-Analysis/
│
├── data/              
│   └── Bank Customer Churn Dataset
│
├── Colab and scripts/
│   ├── (EDA \& analysis) \& python scripts(Model building)
│
├── dashboard/         
│   └── Power BI dashboard (.pbix file)
│
├── images/            
│   └── Dashboard screenshots and visualizations
│
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Exploratory Data Analysis (EDA)

The analysis includes comprehensive data exploration:

- **Data Quality Assessment:** Missing values and data type validation
- **Univariate Analysis:** Individual feature distributions and statistics
- **Bivariate Analysis:** Relationships between features and churn
- **Visualizations:**
  - Boxplots for outlier detection
  - Countplots for categorical distributions
  - Correlation heatmaps for feature relationships

---

## Key Insights

The analysis reveals several critical factors influencing customer churn:

1. **Account Balance:** Customers with low account balance are significantly more likely to churn
2. **Member Activity:** Inactive members demonstrate a substantially higher churn rate
3. **Product Portfolio:** Customers with fewer products tend to leave more frequently
4. **Demographics:** Age and tenure play important roles in churn behavior

---

## Dashboard

The Power BI dashboard provides interactive analysis with the following components:

- Churn distribution overview
- Balance vs. Churn analysis
- Geography-wise performance metrics
- Customer segmentation insights
- Interactive filters for dynamic exploration

---

## How to Run the Project

### Prerequisites
- Python 3.8 or higher
- pip package manager
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/amanverma21134/bank-churn-analysis.git
   cd Bank-Churn-Analysis
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run analysis**
   - Open Google Colab notebook for EDA
   - Or execute Python scripts for model building

---

## Dataset

**Source:** Kaggle – Bank Customer Churn Dataset

The dataset contains comprehensive customer information including demographics, account details, and churn status, enabling robust analysis and pattern identification.

---

## Future Improvements

- Build machine learning models for churn prediction
- Deploy predictive model using Flask or Streamlit
- Implement real-time dashboard integration
- Develop automated reporting pipeline

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Author & Contact

**Aman Verma**  
Jhansi, Uttar Pradesh  
📧 amanverma21134@gmail.com  
🔗 [GitHub Profile](https://github.com/amanverma21134)

---

## Acknowledgments

- Dataset source: Kaggle
- Tools: Python, Power BI, Google Colab
