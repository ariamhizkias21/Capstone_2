# Capstone_2

## EmporiUm Sales Territory Analysis

**Author**: Ariam Hizkias

## Project Introduction 
This project analyzes EmporiUm's in- store sales data for Massachusetts and Connecticut from January 2022 through December 2025.
The purpose of this project is to identify sales trends, compare territory performance, evaluate store revenue, understand customer purchasing behavior, and identify popular product categories.
Using Python, I analyzed the data to find useful business insights and develop marketing recommendations for the next quarter.

## Tools Used 
-Jupyter Notebook
-Pandas
-Matplotlib
-GitHub
-GitHub Desktop

## Datasets
This project  uses five CSV files:
1. **StoreDetail.csv** - Contains store locations, states, store IDs, territory managers, and regional information.
2. **StoreSales.csv** - Contains transaction dates, store IDs, RewardsIDs, product numbers and sale amounts. 
3. **Products.csv** - Contains product information.
4. **ProductsCategories.csv** - Contains product category and subcategory information.
5. **Customer_list.csv** - Contains customer and loyalty program information.
   
 ## Data Preparation
 
  Before analysing the data, I performed several preparation steps using Pnadas:
 -Loaded the five datasets into Jupyter Notebook.
 -Used 'seps="|"' to correctly read the pipe-delimited customer file.
 -Filtered the store and sales datasets to include only Massachusetts and Connecticut.
 -Converted transaction dates into datetime format using 'pd.to_datetime()'.
 -Prepared RewardsIDs for customer analysis whileaccounting for missing values.
 -Merged datasets to connect sales with store, customer , and product information.
   
 - ## Analysis Questions
 - 
  ### Question 1 : Territory Overview
  Identified the stores, store IDs, locations , and territory managers in Massachusetts and Connecticut.

  **Findings:**
  -MassachuseAtts had 18 stores.
  -Connecticut had 8 stores.
  -The analysis included 26 stores in total.
  
  ### Question 2 : Monthly Revenue
  Calculated monthly revenue for each state from 2022 through 2025.
  
  **Findings:**
  -Compared monthly sales trends between Massachusetts and Connecticut.
  -Analyzed revenue changes over the 48- month period.
  -Created a line chart to visualize monthly revenue.

  ### Question 3 :  Store Rankings

  Calculated total revenue for each store and ranked the stores from highest to lowest.

  **Findings:**
  -Worcester, Massachusetts, was the highest- performing store.
  -Worcester generated approximately $602,183.44 in total revenue.
  -Created a bar chart showing the top 10 stores by revenue.

  ### Question 4 : Top Rewards Shoppers
  Analyzed customer spending by matching Rewards IDs with customer IDs.

  **Findings:**
  -Identified the highest-spending loyalty members in each state.
  -Connecticut's highest-spending customer had approximately $4,388.87 in sales.
  -Massachusetts' highest-spending customer had approximately $4,758.92 in sales.

  ### Question 5: Category Performance

  Compared product category revenue and product sales counts in both states.
  **Findings:**
  -Technology & Accessories generated the highest revenue in both states.
  -Connecticut generated approximately $1.71 million in this category.
  -Massachusetts generated approximately $4.06 million in this category.
  -Stationery and Supplies had the highest number of product sales records in both states.
  -Identified the top five products by revenue in each state.

  ### Question 6: Marketing Recommendations

  Based on the analysis, I developed the following recommendations:
  1.Focus more on Technology & Accessories because it generated the highest revenue.
  2.Promote popular products through discounts and special offers.
  3.Encourage Stationery and Supplies purchases through student discounts and product bundles.
  4.Study the successful performance of the Worcester store and identify strategies that could benefit other locations.
  5.Encourage repeat purchases through customer loyalty rewards and special promotions.

  ## Visualizations
  This project includes Matplotlib visualizations to help communicate the findings.
  -**Line Chart:** Comapres montly revenue between Massachusetts and Connecticut.
  -**Bar Chart:** Displays the top 10 stores by total revenue.
  
  ## Conclusion 
  This project helped me develop practical experience using Python for business data analysis.
  I learned how to load and prepare datasets, filter information, merge multiple datasets , group and calculate sales data, analyze customer spending and create       visualizations using Matplotlib.
  The results showed that Massachusetts generated higher sales than Connecticut, Technology and Accessories produced the highest revenue in both states, and Worcester was the top-performing store.
  Overall, this analysis demonstrates how data can be used to identify business opportunities and support marketing decisions.

  ## Project Files

   **Hizkias_sales_analysis.ipynb**- Jupyter Notebook containing the Python code, analysis, results, and visualizations. 
   **StoreDetail.csv** - Contains store locations, states, store IDs, territory managers, and regional information.
   **StoreSales.csv** - Contains transaction dates, store IDs, RewardsIDs, product numbers and sale amounts. 
   **Products.csv** - Contains product information.
   **ProductsCategories.csv** - Contains product category and subcategory information.
   **Customer_list.csv** - Contains customer and loyalty program information.
     
  ## Video Presentation
  
  
  
  
  

  
  
  
  
  
  

  
  
  




