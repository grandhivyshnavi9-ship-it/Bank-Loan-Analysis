# Bank Loan Analysis Report

## Project Description
This project analyzes bank loan data to provide insights into loan applications, funded amounts, repayments, and borrower characteristics. 
The goal is to understand trends in loan issuance, repayment, and identify good vs bad loans for better financial decision-making.

## Tools & Technologies
- Python
- Libraries: pandas, numpy, matplotlib, seaborn, plotly
- Jupyter Notebook

## Data Source
- financial_loan.xlsx – dataset containing loan applications, funded amounts, repayment, borrower details, and loan statuses.

## Key Analysis & Features
1. *Overall Metrics*
   - Total loan applications
   - Month-to-date (MTD) loan applications
   - Total funded amount (overall & MTD)
   - Total amount received (overall & MTD)
   - Average interest rate
   - Average Debt-to-Income ratio (DTI)

2. *Loan Quality Metrics*
   - Good Loans: Fully Paid & Current
     - Number of applications
     - Funded amount (in millions)
     - Total amount received (in millions)
     - Percentage of total loans
   - Bad Loans: Charged Off
     - Number of applications
     - Funded amount (in millions)
     - Total amount received (in millions)
     - Percentage of total loans

3. *Monthly Trends*
   - Funded amount by month (line + area chart)
   - Total received amount by month
   - Loan applications by month

4. *Regional Analysis*
   - Total funded amount by state (horizontal bar chart)

5. *Loan Term Analysis*
   - Total funded amount by loan term (pie chart)

6. *Employment Length Analysis*
   - Total funded amount by employment length (horizontal bar chart)

7. *Loan Purpose Analysis*
   - Total funded amount by loan purpose (horizontal bar chart)

8. *Home Ownership Analysis*
   - Total funded amount by home ownership (treemap chart using Plotly)

## How to Run
1. Make sure Python and required libraries are installed (pandas, numpy, matplotlib, seaborn, plotly).
2. Download the dataset financial_loan.xlsx and place it in a known directory.
3. Open the Jupyter Notebook and update the file path to the dataset.
4. Run all cells to generate the metrics and visualizations.

## Author
Vyshnavi Grandhi
