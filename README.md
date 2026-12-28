# Customer Churn Analysis

Exploratory data analysis (EDA) of customer churn using Python. The goal is to understand which customers leave and what they have in common.

## Objective
- Measure the overall churn rate
- Compare churned and retained customers by tenure, charges, contract and internet service
- Suggest ways to improve retention

## Dataset
[Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn): 7,043 rows and 21 columns covering demographics, services, contract type, charges and churn status.

## Data Cleaning
- Converted `TotalCharges` from text to numeric
- Removed 11 rows with missing `TotalCharges`, leaving 7,032 records
- Checked for duplicate rows and customer IDs (none found)

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook (in VS Code)

## Key Findings
- **Churn rate:** 26.58% (1,869 of 7,032 customers).
- **Tenure:** churned customers had a median tenure of about 17 months, compared with about 38 months for retained customers.
- **Monthly charges:** the median was about 80 for churned customers and 61 for retained customers.
## Charts
![Churn distribution](Customer%20Churn%20Distribution%20Chart.png)
![Tenure vs churn](Customer%20Tenure%20vs%20Churn%20Chart.png)
![Monthly charges vs churn](Monthly%20Charges%20vs%20Churn%20Chart.png)

## Recommendations
- Pay more attention to customers who recently joined.
- Understand why customers paying higher monthly charges are leaving.
- Collect feedback from customers who are thinking about cancelling.

## How to Run
1. Download this repository.
2. Install the libraries: `pip install -r requirements.txt`
3. Download the dataset from the link above and place the CSV in the same folder as the notebook.
4. Open `Customer_Churn_Analysis.ipynb` and run all cells.

## Author
S Sainanda Rani
