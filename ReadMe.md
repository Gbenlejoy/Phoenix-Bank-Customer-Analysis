# Phoenix Bank Customer Analysis
The **Phoenix Bank Customer Analysis** project aims to explore, clean, and analyze customer account data to identify patterns in demographics, account balances, estimated salaries, and geographical distribution.  
The goal is to gain actionable insights that can help Phoenix Bank improve customer retention, target marketing campaigns, and enhance financial decision-making.

## Problem Statement

To explore and analyze Phoenix bank customer dataset to uncover valuable insights for the bank's decision-making process with focus on understanding the demographic and financial characteristics of the bank's customers, identifying trends and patterns in customer engagement, and highlighting potential areas for business improvement (e.g., customer retention or service optimization).


## Objectives
- Explore and understand the dataset structure.
- Merge customer demographic and account data.
- Handle missing values and duplicates.
- Convert data types for accurate analysis.
- Create meaningful categories (e.g., salary brackets).
- Visualize customer distribution across geographies.

## Data

This analysis combines **two datasets**:
1. **Customer Information** – Contains personal details such as `CustomerId`, `Surname`, `Geography`, `Gender`, `Age`, and `EstimatedSalary`.
2. **Account Information** – Contains account details such as `CustomerId`, `Balance`, `Tenure`, and other banking metrics.

These data sets were merged to form the combined dataset on CustomerID

The data was cleaned by droping the duplicated tenure column, droping the rows which had null for age and surname and changing the data types to their appropriate types. 

The data was (9997,13)- it had 9997 rows and 13 columns.

CustomerId: A unique identifier for each customer.

Surname: The customer's last name.

CreditScore: A numerical value representing the customer's credit score.

Geography: The country where the customer resides (France, Spain or Germany).

Gender: The customer's gender (Male or Female).

Age: The customer's age.

EstimatedSalary: The estimated salary of the customer.

Balance: The customer's account balance.

NumOfProducts: The number of bank products the customer uses (e.g., savings account, credit card).

HasCrCard: Whether the customer has a credit card (1 = yes, 0 = no).

Tenure: The number of years the customer has been with the bank.

IsActiveMember: Whether the customer is an active member (1 = yes, 0 = no).

Exited: Whether the customer has churned (1 = yes, 0 = no).

Age_Category: Categorizing customer age (less than 30 = young adult, 30-54 = middle aged adult, 55 and above = senior citizen).

CrScore_Category: categorizing customer credit score (less than 400 = low, 400-599 = medium, 600 and above = high).

Tenure_Category: categorizing customer tenure (less than 5 = low tenure, 5 - 7 = medium, 8 and above = high).

Salary_Category: categorizing customer estimated salary (less than 100,168 = low, 100,168 - 149,381 = medium, 149382 and above = high).

## Insights
Overall Retention is Strong
Only 20.37% of customers have churned, while 79.63% remain active, suggesting a generally positive customer experience and satisfaction with Phoenix Bank’s offerings.

Credit Card Ownership Shows Stability
Among customers holding credit cards, just 734 (15%) have left, compared to 4,414 who stayed. This points to minimal dissatisfaction related to credit card products.

Low Multi-Product Usage Among Credit Card Holders
Fewer than 3% of customers with credit cards are using more than two products, indicating untapped potential for cross-selling.


Gender Trends in Churn
A notable 1,139 female customers have exited, accounting for 56% of total churn, which is higher compared to male customers.

Age Group Insights
Middle-aged customers appear more prone to leaving, potentially reflecting life-stage shifts or lower brand commitment.


Onboarding is Critical
Newer customers are exiting at higher rates, pointing to the need for a stronger onboarding and early engagement process.

Geographic Differences
Churn is highest among German customers, with Spain showing lower exit rates.

Income-Based Retention Patterns
Customers with lower salaries tend to remain loyal, possibly because they perceive strong value in maintaining their accounts.

## Conclusions and recommendations

Enhance Onboarding Experience
Streamline and personalize the onboarding process to help new customers quickly understand and benefit from Phoenix Bank’s services, reducing the risk of early churn.

Promote Product Adoption
Introduce targeted campaigns and cross-selling strategies to encourage customers to explore and adopt additional banking products.

Simplify Complex Offerings for High-Value Customers
Break down complex financial products into clear, user-friendly formats, ensuring premium clients can easily engage with and use them effectively.

Address Demographic-Specific Attrition
Investigate and address the factors driving higher attrition rates among women and middle-aged customers through tailored engagement programs and service improvements.


Reduce Attrition in Key Markets
Conduct a detailed analysis of German customer churn to identify dissatisfaction drivers, then refine products and services to better match local needs.

Reward Loyalty Among Low-Income Customers
Maintain and expand initiatives that provide meaningful value to loyal, low-income customers, reinforcing trust and long-term relationships.