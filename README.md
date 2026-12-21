**CPI Inflation Analysis Using Excel**
**Project Overview**

This project is about analyzing inflation trends in India using Consumer Price Index (CPI) data.

Inflation means an increase in the prices of goods and services over time. CPI helps us understand how the prices of everyday items such as food, fuel, clothing, transportation, and healthcare change.

In this project, I worked with CPI data to understand inflation trends in India and identify which categories experienced significant price changes.

I used Microsoft Excel to clean the data, perform calculations, analyze trends, and answer five important questions.

The main objective was to understand how inflation changed over time, which categories contributed the most to the analysis, and how major events such as COVID-19 and changes in crude oil prices were related to price movements.

Tools Used
Microsoft Excel
Data Cleaning
Pivot Tables
Excel Formulas
Data Analysis
Percentage Calculations
Correlation Analysis
Data Visualization
Dataset Information

**The dataset contains information about CPI in India from January 2013 to May 2023.**

It includes three sectors:

Rural
Urban
Rural + Urban (Combined)

**The dataset contains different categories, such as:**

Food and Beverages
Cereals
Vegetables
Fruits
Milk and Milk Products
Meat and Fish
Clothing and Footwear
Housing
Fuel and Light
Healthcare
Transportation
Education
Other Goods and Services
Data Cleaning and Preparation

**Before starting the analysis, I prepared the dataset to make it suitable for calculations.**

The following steps were performed:

Checked the dataset for missing values.
Handled missing values using the methods explained in the Excel workbook.
Organized the data by year, month, and sector.
Created broader categories by combining similar products.
Used Excel formulas and Pivot Tables to summarize the data.
Created separate worksheets for each question.

**The original data was kept separately so that it could be compared with the cleaned data whenever required.**

**Project Questions and Analysis**

**Question 1: Which category contributes the most to CPI?**

Objective

The first question was to identify which broader category had the highest contribution based on the latest available month's data.

What I Did

I used the CPI data for May 2023.

I combined similar products into broader categories.

For example:

Food includes cereals, vegetables, fruits, milk, meat, and other food products.
Energy includes fuel and transportation-related categories.
Essential Services includes housing, education, and household services.
Other groups include Health, Apparel, and Miscellaneous.

After creating these categories, I calculated their percentage shares based on the combined index values.

I made sure the percentages added up to 100%.

**Observation**

For the combined Rural + Urban sector:

Food: 49.56%
Apparel: 11.89%
Miscellaneous: 11.77%
Essential Services: 11.34%
Health: 7.97%
Energy: 7.47%

Food had the highest share among all the broader categories.

**Conclusion**

Food was the largest category in my calculation.

This shows that food-related products formed a major portion of the combined category index values used in this analysis.

These percentages represent the shares calculated in my Excel workbook, not the official CPI expenditure weights.

**Question 2: Which year had the highest year-on-year inflation?**
Objective

The second question was to analyze how inflation changed every year starting from 2017.

The goal was to identify the year with the highest inflation and understand the possible reasons behind it.

**What I Did**

I selected the combined Rural + Urban CPI data.

I calculated the average General CPI Index for each year.

Then I calculated the percentage increase compared with the previous year.

The formula used was:

Inflation (%) = ((Current Year CPI - Previous Year CPI) / Previous Year CPI) × 100

I also used Pivot Tables to summarize the yearly CPI values.

**Observation**

**The analysis showed that:**

Inflation increased at different rates across the years.
The annual average CPI growth rate was approximately 5.81% in 2021.
It increased to approximately 6.62% in 2022.

Among the years analyzed from 2017 to 2022, the highest annual average growth was observed in 2022.

Possible Reasons for High Inflation in 2022

**Some possible reasons include:**

Increase in global crude oil prices.
Higher transportation and fuel costs.
Supply chain disruptions after COVID-19.
Increase in food prices.
Higher international commodity prices.
Effects of the Russia-Ukraine conflict on global prices.
Conclusion

The year 2022 recorded the highest annual average CPI growth in my analysis.

This indicates that the overall price level increased faster during 2022 compared with the other years included in the comparison.

**Question 3: Month-on-Month Food Inflation Analysis**
Objective

The third question was to analyze changes in food prices over the 12-month period ending May 2023.

The main goals were:

Identify the month with the highest food inflation.
Identify the month with the lowest food inflation.
Understand which individual food categories experienced the biggest price changes.
What I Did

I selected the combined Rural + Urban CPI data from June 2022 to May 2023.

I calculated the month-on-month percentage change in the broader Food category.

The formula used was:

Monthly Inflation (%) = ((Current Month CPI - Previous Month CPI) / Previous Month CPI) × 100

**I also analyzed individual food categories such as:**

Cereals
Vegetables
Fruits
Milk
Meat and Fish
Eggs
Oils and Fats
Spices

I performed the calculations in two separate worksheets.

**Observation**

The analysis showed that food prices increased in some months and decreased in others.

For the broader Food category:

May 2023 recorded the highest monthly increase of approximately 0.76%.
February 2023 recorded the largest monthly decrease of approximately 0.59%.

For individual food categories:

Spices showed the largest positive sum of monthly percentage changes.
Oils and Fats showed the largest negative sum of monthly percentage changes.

**Conclusion**

Food inflation did not remain constant throughout the year.

Some food categories experienced higher price increases, while others showed a decline.

This analysis helped me understand how different food items contribute to changes in overall food prices.

**Question 4: Impact of COVID-19 on Inflation**
Objective

The fourth question was to understand how inflation trends changed before, during, and after the COVID-19 pandemic.

**The main focus was on:**

Food
Healthcare
Essential Services
What I Did

I analyzed CPI data from 2017 to 2022.

I divided the analysis into three periods:

Pre-COVID Period
COVID Period
Post-COVID Period

I used Pivot Tables to calculate the average index values for Food, Health, and Essential Services across different years.

I compared the changes to understand how prices moved around the pandemic period.

**Observation**

The analysis showed that the index values of major categories generally increased over time.

For example, the average combined Food category index values were approximately:

2019: 1,833.06
2020: 1,985.27
2022: 2,243.22

Similar upward movements were observed in Healthcare and Essential Services.

The pandemic period was associated with several economic challenges, including:

Supply chain disruptions
Transportation restrictions
Changes in consumer demand
Higher healthcare requirements
Changes in production and distribution costs

These factors may have influenced price movements.

**Conclusion**

The analysis showed increases in the selected CPI category index values during the years surrounding COVID-19.

The results helped me compare price trends before, during, and after the pandemic.

However, this analysis does not establish that COVID-19 alone caused the observed increases.

**Question 5: Relationship Between Crude Oil Prices and Inflation**
Objective

The fifth question was to understand whether changes in imported crude oil prices were related to changes in CPI categories in India.

The analysis focused on the period from 2021 to 2023.

**What I Did**

I used imported crude oil data and compared it with CPI category values.

The Excel analysis covered 24 months, from April 2021 to March 2023.

I used the CORREL function in Excel to calculate the relationship between crude oil values and different CPI categories.

Correlation helps us understand whether two sets of numbers tend to move in the same direction.

A positive correlation means that both values generally move in the same direction.

A negative correlation means that they generally move in opposite directions.

**Observation**

The five categories with the highest positive correlation values in my analysis were:

Category	Correlation
Oils and Fats	0.775
Meat and Fish	0.773
Transport and Communication	0.766
Recreation and Amusement	0.699
Food and Beverages	0.674

Oils and Fats showed the strongest positive correlation with imported crude oil values.

Meat and Fish and Transport and Communication also showed relatively strong positive correlations.

**Conclusion**

The analysis showed that several CPI categories had a positive relationship with imported crude oil values during the selected period.

This suggests that movements in global oil prices may be associated with changes in the prices of certain goods and services.

However, correlation does not necessarily mean that changes in crude oil prices directly caused these price changes.

**Key Findings**

After completing all five questions, I identified the following findings:

Food had the highest share in the latest month's broad-category analysis.

The highest annual average CPI growth among the years analyzed was observed in 2022.

Food prices changed from month to month, with some categories experiencing increases and others decreases.

The index values for Food, Healthcare, and Essential Services generally increased across the years surrounding the COVID-19 pandemic.

Imported crude oil values showed positive correlations with several CPI categories, especially Oils and Fats, Meat and Fish, and Transport.

**Skills Gained From This Project**

By completing this project, I improved my practical knowledge of Microsoft Excel and data analysis.

The main skills I developed include:

Cleaning and preparing datasets
Handling missing values
Creating broader categories
Working with Pivot Tables
Using Excel formulas
Calculating percentage changes
Analyzing monthly and yearly trends
Performing correlation analysis
Interpreting data
Identifying important findings
Presenting results in understandable language
Overall Project Conclusion

**This CPI Inflation Analysis project helped me understand how consumer prices changed in India over time.**

By working with CPI data, I was able to identify important trends across food, healthcare, fuel, transportation, and other everyday categories.

I also learned how to compare inflation across different years, study price changes during major events such as COVID-19, and examine the relationship between crude oil prices and consumer prices.

Most importantly, this project helped me develop practical Excel skills and understand how data analysis can be used to answer real-world economic questions.

**Project Files**

**The Excel workbook contains:**

Raw Data
Notes
Cleaned Data
Broader Categories
Question 1
Question 2
Question 3(a)
Question 3(b)
Question 4
Question 5

**All five case-study questions have been analyzed in their respective Excel worksheets.**

**Data Sources**
CPI data: Provided in the original case-study dataset.
Imported crude oil data: Petroleum Planning & Analysis Cell (PPAC), as mentioned in the workbook.

**About Me

Name: Nikunj Goyal

Project: CPI Inflation Analysis Using Excel

Field: Data Analytics

Tools: Microsoft Excel**

This project is part of my practical learning journey in Data Analytics.
