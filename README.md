# Gezinomi: Rule-Based Customer Segmentation

This projects goal is to develop a rule-based customer segmentation model by analyzing sales data from Gezinomi, a hotel and tourism company. The goal is to examine current customer profiles to identify the most profitable segments and develop targeted pricing strategies tailored to these segments.

## On Kaggle

You can also view this project as a Kaggle Notebook:  
🔗 [Gezinomi Customer Segmentation - Kaggle Notebook](https://www.kaggle.com/code/berkekadirsinapl/customer-segmentation-gezinomi/notebook)

## DATASET
Unfortunatelly I cant share the dataset due to privacy policies but the dataset contains sales transactions made through the Gezinomi platform. Each transaction includes key information such as:

SaleCityName: City where the hotel is located

ConceptName: Hotel concept (e.g., "All Inclusive")

Seasons: Season of the sale (e.g., "High", "Low")

Price: Price of the transaction

SaleCheckInDayDiff: Difference in days between the sale date and check-in date

## Methodology
1. Exploratory Data Analysis (EDA)

Distribution analyses were performed to understand the impact of categorical variables like city, concept, and season on the number of sales and total revenue.

2. Feature Engineering: Sales-Level-Based Persona

A new feature called Sales_Level_Based was created by combining multiple categorical variables — SaleCityName, ConceptName, and Seasons. This creates a unique persona for each customer profile.

3. Segmentation

Each persona was segmented into four income levels (A, B, C, D) based on average price, This forms the basis of the rule based segmentation model.

## Implementation

The model was implemented as a Pandas DataFrame named agg_df, which contains:

Each unique persona (Sales_Level_Based)

The average transaction price

The assigned segment (A,B,C,D)

To predict for a new customer profile:

Combine SaleCityName, ConceptName, and Seasons into a new Sales_Level_Based key.

Search this key in agg_df to find the segment and expected average price.
