# **CPI Inflation Analysis Using Excel**

## **Project Overview**

This project focuses on analyzing inflation trends in India using **Consumer Price Index (CPI)** data. Inflation measures the increase in the prices of goods and services over time, and CPI helps us understand how the prices of everyday essentials—such as food, fuel, clothing, transportation, and healthcare—change.

In this project, I used **Microsoft Excel** to clean the dataset, perform calculations, analyze trends, and answer five key analytical questions. The main objective was to evaluate how inflation evolved over time, determine which categories contributed the most to the analysis, and examine how major events—such as the COVID-19 pandemic and fluctuations in crude oil prices—related to consumer price movements.

---

## **Tools & Skills Used**

* **Microsoft Excel**
* Data Cleaning & Preparation
* Pivot Tables
* Excel Formulas & Percentage Calculations
* Correlation Analysis (`CORREL`)
* Trend Analysis & Data Visualization

---

## **Dataset Information**

The dataset contains India's CPI data from **January 2013 to May 2023**, covering three sectors:
* Rural
* Urban
* Rural + Urban (Combined)

**Key Categories Included:**
* Food and Beverages (Cereals, Vegetables, Fruits, Milk and Milk Products, Meat and Fish)
* Clothing and Footwear
* Housing
* Fuel and Light
* Healthcare
* Transportation
* Education
* Other Goods and Services

---

## **Data Cleaning and Preparation**

Before starting the analysis, I prepared the dataset to ensure accurate calculations:
* Checked the dataset for missing values and handled them using the methods documented in the Excel workbook.
* Organized the data chronologically by year, month, and sector.
* Created broader categories (buckets) by combining similar items.
* Used Excel formulas and Pivot Tables to summarize metrics.
* Built separate worksheets for each analytical question.
* Preserved the original raw data in a separate sheet for reference and validation.

---

## **Project Questions and Analysis**

### **Question 1: Which category contributes the most to CPI?**

**Objective:**  
Identify which broader category had the highest contribution based on the latest available month's data.

**Methodology:**  
Using **May 2023** CPI data, I combined similar products into broader categories:
* **Food:** Cereals, vegetables, fruits, milk, meat, and other food products
* **Energy:** Fuel and transportation-related categories
* **Essential Services:** Housing, education, and household services
* **Other Groups:** Health, Apparel, and Miscellaneous

After creating these buckets, I calculated each category's percentage share based on combined index values, ensuring the total added up to **100%**.

**Observation (Rural + Urban Combined):**

| Category | Share (%) |
| :--- | :--- |
| **Food** | **49.56%** |
| Apparel | 11.89% |
| Miscellaneous | 11.77% |
| Essential Services | 11.34% |
| Health | 7.97% |
| Energy | 7.47% |

**Conclusion:**  
**Food** was the largest category in this calculation, accounting for nearly half of the combined category index values used in this analysis. *(Note: These percentages represent shares calculated in my Excel workbook, not official CPI expenditure weights.)*

---

### **Question 2: Which year had the highest year-on-year inflation?**

**Objective:**  
Analyze how inflation changed annually starting from 2017, identify the year with the highest inflation, and explore possible contributing factors.

**Methodology:**  
Using combined Rural + Urban CPI data, I summarized yearly values with Pivot Tables, calculated the average General CPI Index per year, and computed the Year-on-Year (Y-o-Y) percentage increase:

`Inflation (%) = ((Current Year CPI - Previous Year CPI) / Previous Year CPI) × 100`

**Observation:**
* **2021 Annual Average CPI Growth:** ~5.81%
* **2022 Annual Average CPI Growth:** ~6.62%

Among the years analyzed from 2017 to 2022, the highest annual average growth was recorded in **2022**.

**Possible Reasons for High Inflation in 2022:**
* Surge in global crude oil prices
* Higher transportation and fuel costs
* Post-COVID-19 supply chain disruptions
* Rising food and international commodity prices
* Global economic impact of the Russia-Ukraine conflict

**Conclusion:**  
**2022** recorded the highest annual average CPI growth in this analysis, indicating that the overall price level rose faster in 2022 compared to the other years studied.

---

### **Question 3: Month-on-Month Food Inflation Analysis**

**Objective:**  
Analyze changes in food prices over the 12-month period ending **May 2023** to identify the highest and lowest inflation months and examine individual food categories.

**Methodology:**  
Using combined Rural + Urban CPI data from **June 2022 to May 2023**, I calculated month-on-month percentage changes across the broader Food category and individual items (Cereals, Vegetables, Fruits, Milk, Meat and Fish, Eggs, Oils and Fats, and Spices) in two separate worksheets:

`Monthly Inflation (%) = ((Current Month CPI - Previous Month CPI) / Previous Month CPI) × 100`

**Observation:**
* **Broader Food Category:**
  * **Highest Monthly Increase:** May 2023 (**+0.76%**)
  * **Largest Monthly Decrease:** February 2023 (**-0.59%**)
* **Individual Food Categories:**
  * **Spices** recorded the largest positive sum of monthly percentage changes.
  * **Oils and Fats** recorded the largest negative sum of monthly percentage changes.

**Conclusion:**  
Food inflation fluctuated noticeably throughout the year, with some categories driving upward price pressure while others experienced declines.

---

### **Question 4: Impact of COVID-19 on Inflation**

**Objective:**  
Compare inflation trends before, during, and after the COVID-19 pandemic across **Food**, **Healthcare**, and **Essential Services**.

**Methodology:**  
I analyzed CPI data from **2017 to 2022**, segmented into three periods (**Pre-COVID**, **COVID**, and **Post-COVID**), using Pivot Tables to compute average index values for each focus category.

**Observation:**  
Index values across major categories generally trended upward over time. For example, average combined **Food** category index values were approximately:
* **2019:** 1,833.06
* **2020:** 1,985.27
* **2022:** 2,243.22

Similar upward movements were observed in Healthcare and Essential Services. Key pandemic-era factors associated with economic shifts included supply chain disruptions, transportation restrictions, changing consumer demand, higher healthcare needs, and elevated production/distribution costs.

**Conclusion:**  
The analysis highlights steady increases in the selected CPI category index values across the years surrounding COVID-19. *(Note: This observational trend does not establish that COVID-19 alone caused the price increases.)*

---

### **Question 5: Relationship Between Crude Oil Prices and Inflation**

**Objective:**  
Examine whether changes in imported crude oil prices correlated with changes in India's CPI categories between **2021 and 2023**.

**Methodology:**  
Using **24 months** of data (**April 2021 to March 2023**), I applied Excel's `CORREL` function to measure the linear relationship between imported crude oil values and individual CPI categories (where a positive value indicates movement in the same direction and a negative value indicates opposite movement).

**Observation (Top 5 Positive Correlations):**

| Category | Correlation |
| :--- | :--- |
| **Oils and Fats** | **0.775** |
| Meat and Fish | 0.773 |
| Transport and Communication | 0.766 |
| Recreation and Amusement | 0.699 |
| Food and Beverages | 0.674 |

**Conclusion:**  
Several CPI categories—most notably **Oils and Fats**, **Meat and Fish**, and **Transport and Communication**—showed relatively strong positive correlations with imported crude oil prices during the observed period. *(Note: Correlation indicates association, not necessarily direct causation.)*

---

## **Key Findings**

* **Food** held the largest share (**49.56%**) in the latest month's (May 2023) broad-category analysis.
* **2022** recorded the highest annual average CPI growth (**~6.62%**) among the years analyzed (2017–2022).
* Month-on-month food prices varied across the year ending May 2023, peaking in **May 2023 (+0.76%)** and dipping most in **February 2023 (-0.59%)**.
* Index values for **Food**, **Healthcare**, and **Essential Services** generally increased before, during, and after the COVID-19 pandemic period.
* Imported crude oil values showed strong positive correlations with **Oils and Fats (0.775)**, **Meat and Fish (0.773)**, and **Transport and Communication (0.766)**.

---

## **Skills Gained From This Project**

* Cleaning and preparing raw datasets & handling missing values
* Grouping granular items into broader analytical categories
* Building Pivot Tables and dynamic Excel formulas
* Calculating Y-o-Y and M-o-M percentage changes
* Conducting correlation analysis using `CORREL`
* Interpreting economic data and presenting clear, actionable insights

---

## **Overall Project Conclusion**

This **CPI Inflation Analysis** project provided practical insight into how consumer prices shifted in India over time across food, healthcare, fuel, transportation, and essential services. It strengthened my hands-on Microsoft Excel skills and demonstrated how structured data analysis can be used to answer real-world economic questions.

---

## **Project Files (Workbook Worksheets)**

The Excel workbook includes the following tabs:
* `Raw Data`
* `Notes`
* `Cleaned Data`
* `Broader Categories`
* `Question 1`
* `Question 2`
* `Question 3(a)`
* `Question 3(b)`
* `Question 4`
* `Question 5`

---

## **Data Sources**

* **CPI Data:** Provided in the original case-study dataset.
* **Imported Crude Oil Data:** Petroleum Planning & Analysis Cell (PPAC), as referenced in the workbook.

---

## **About Me**

* **Name:** Nikunj Goyal
* **Project:** CPI Inflation Analysis Using Excel
* **Field:** Data Analytics
* **Tools:** Microsoft Excel

*This project is part of my practical learning journey in Data Analytics.*
