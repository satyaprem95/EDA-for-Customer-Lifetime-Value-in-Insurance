# EDA-for-Customer-Lifetime-Value-in-Insurance

## Objective: 
Insurance companies collect large amounts of customer data, including demographics, policies, premiums, claims, and customer lifetime value (CLV). However, without structured analysis, it is difficult to identify the key factors influencing profitability, risk, and customer retention.

This project performs Exploratory Data Analysis (EDA) on an auto insurance dataset to:

Understand customer demographics and policy preferences.

Identify drivers of Customer Lifetime Value (CLV).

Analyze claim patterns and risk indicators.

Provide data-backed insights for strategic decision-making.

## Dataset Description: 
This Dataset taken from github . This dataset  represents Customer lifetime value of an Auto Insurance Company in the United States, it includes over 24 features and 9134 records to analyze the lifetime value of Customer.

## FEW EDA PLOTS:
<img width="940" height="519" alt="image" src="https://github.com/user-attachments/assets/52d9bd31-a5d4-446e-ba60-e352f9315dea" />
Based on the graph, the majority of customers have a low lifetime value (CLV), with a small number of customers generating very high values. The distribution is highly skewed to the right, indicating that most of the customer base contributes a small amount to the total revenue, while a few high-value customers contribute a disproportionately large amount.

<img width="940" height="639" alt="image" src="https://github.com/user-attachments/assets/16d90574-eced-4d76-be6f-9522130bde74" />
This plot compares Customer Lifetime Value (CLV) across coverage types, showing that Premium coverage customers generally have higher CLV and more spread than Basic or Extended. Most outliers and higher values are found in the Premium group, highlighting greater revenue opportunity in this segment.

<img width="940" height="564" alt="image" src="https://github.com/user-attachments/assets/ce22685f-3fe1-4522-9e00-e870d6ebe6d9" />
This heatmap shows the correlation between numerical features; Customer Lifetime Value (CLV) is most positively correlated with Monthly Premium Auto and Total Claim Amount, and has very weak or negligible correlations with other features. This means premium and claim amounts are the strongest indicators of CLV among the features analyzed.

<img width="940" height="463" alt="image" src="https://github.com/user-attachments/assets/e6f0e90a-7430-4756-9c8d-05c724cd29a6" />
This plot shows how Customer Lifetime Value (CLV) varies by both vehicle class and coverage type, with Luxury vehicles and Premium or Extended coverage consistently resulting in higher CLV. The impact is most pronounced for Luxury Cars and Luxury SUVs, highlighting these as the most valuable segments.

<img width="940" height="692" alt="image" src="https://github.com/user-attachments/assets/964d6133-dbf3-4f8a-b752-e869d1cbe0e9" />
This plot reveals that average Customer Lifetime Value (CLV) peaks sharply for customers with 2 policies, and then stabilizes at a higher level for those with 3 or more policies compared to single-policy holders. Customers with only one policy have the lowest CLV, highlighting the significant value in cross-selling additional policies.

Few other EDA plots are available on .ipynb file.

#Conclusion:
The EDA revealed key patterns in customer demographics, policies, and claims that directly influence Customer Lifetime Value (CLV). These insights can help stakeholders optimize policy offerings, improve risk assessment, and strengthen data-driven decision-making.






