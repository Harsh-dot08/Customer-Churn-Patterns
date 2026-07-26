# Telecom Customer Churn Analysis

This project performs an exploratory data analysis (EDA) on a telecom customer churn dataset to understand the factors influencing customer churn and gain insights for reducing churn rates.

## Dataset Overview

The dataset contains 7,043 customer records and 21 attributes, including demographic information, service subscription details, account information, and churn status.

Key attributes include:
- Gender
- Senior Citizen status
- Partner and Dependents status
- Tenure (months with the company)
- Phone and Internet service details
- Contract type (Month-to-month, One year, Two year)
- Payment method
- Monthly Charges and Total Charges
- Churn (Yes/No)

## Key Insights from EDA

- **Churn Rate**: Approximately 16.2% of customers churned.
- **Tenure**: Customers with shorter tenure, especially month-to-month contract holders, show significantly higher churn rates compared to customers with long-term contracts who demonstrate stronger loyalty.
- **Contract Type**: Month-to-month contract customers have the highest churn, while two-year contract customers have the lowest churn.
- **Payment Method**: Customers using Electronic Check payment method experience notably higher churn compared to those using automatic payments like Bank Transfer or Credit Card.
- **Senior Citizens**: Senior citizen customers have a higher churn rate relative to their proportion in the dataset.
- **Gender**: Females have a slightly higher churn count than males, but churn rates are similar across genders.
- **Phone Service**: Customers with phone service churn more than customers without phone service.
- **Multiple Lines**: Customers with multiple phone lines exhibit higher churn.
- **Internet Service & Security**: Customers without online security are more prone to churn.
- **Monthly Charges and Total Charges**: Higher monthly charges correlate with higher churn probability.

## Data Quality and Preprocessing

- Missing values in `TotalCharges` were imputed with zeros and converted to numeric type.
- Categorical variables were converted into suitable formats for analysis.
- No significant duplicate or missing data after preprocessing.

## Recommendations

- **Promote Long-term Contracts**: Encourage customers to shift from month-to-month to one or two-year contracts to improve retention.
- **Payment Method Incentives**: Provide incentives for customers to switch from Electronic Check to automatic payment methods to reduce churn.
- **Targeted Support for Senior Citizens**: Develop tailored retention offers and better customer support for senior customers to lower their churn.
- **Enhance Online Security Services**: Promote online security subscriptions among customers, as this service reduces churn.
- **Optimize Phone Service Plans**: Evaluate phone service and multiple line offerings, identifying if better packages or pricing can reduce churn among these groups.
- **Billing and Charges Review**: Consider revising pricing or offering discounts for customers with high monthly charges who are at risk of churn.
- **Customer Engagement and Feedback**: Regularly engage and gather feedback from high churn risk groups to proactively manage issues.

## Technologies Used

- Python (Pandas, NumPy)
- Data Visualization (Matplotlib, Seaborn)


