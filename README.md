
GROCERY COFFE Sales Retail Dashboard

Dashboard Link: https://capgemini-my.sharepoint.com/personal/jagadeesan_mohan_capgemini_com/Documents/Desktop/UDEMY%20cOURSE/Data%20Analysis%20Projects/Excel%20Project/Retail%20-%20Sales%20Excel%20Dashboard.xlsm?web=1


#Data Modeling

“I used a Star Schema data model for the Grocery Sales Dashboard.
The Sales table acts as the fact table and connects to four dimension tables: Customers, Products, Stores, and Calendar.
I created one-to-many relationships using primary and foreign keys such as Customer ID, Product ID, Store ID, and Date.
This structure ensures clean filtering, better performance, and allows flexible reporting across product category, customer segmentation, store location, and time.”




![Image](https://github.com/user-attachments/assets/87bd876f-c84b-4641-8384-fa88bfb70044)


🟩 Overall Story of the Dashboard
This dashboard presents a healthy and balanced retail environment:
✔ Products like Snacks and Drinks dominate both quantity and revenue.
✔ Most stores perform consistently with no huge gap.
✔ Self-employed and retired customers drive the maximum sales.
✔ Daily sales stay stable with a predictable trend.
✔ Filters allow deep, flexible analysis across time, size, gender, and management.
The dashboard is clean, intuitive, and provides all key metrics a retail manager needs for decision-making.





In the world of grocery retail, the month unfolded with a dynamic rhythm, revealing powerful insights about customer preferences, store performance, and purchasing behavior.
🛒 Product Preferences: What Customers Loved
Snacks continued to be the superstar of the month. With over 35,000 units sold and revenue crossing 1.5 lakh, they held the top spot effortlessly. Drinks followed closely behind, showing strong demand with similar revenue figures.
But the surprise came from Jelly, which—despite being a smaller category—generated an impressive 1.06 lakh in sales. This suggests that customers are increasingly exploring fun, colourful items, perhaps driven by younger audiences or festive moods.
🏬 Store Performance: Westend Takes the Lead
Among all stores, Westend emerged as the strongest performing outlet with the highest quantity and revenue, indicating strong footfall and customer loyalty.
Stores like Southwest, Southie, and Northeast held steady positions, showing consistent month‑to‑month performance. Even though the difference between them wasn’t dramatic, it clearly highlighted healthy competition across regions.
👥 Profession‑Wise Insights: Who Bought the Most?
Professionals and self-employed customers contributed majorly to overall revenue. The self-employed group topped the list with revenue of 1.62 lakh, followed by the retired group, showing surprising engagement with over 1.25 lakh in spend.
This pattern reflects two strong customer segments:

Those with flexible schedules (self-employed, retired)
Those who likely shop more frequently or in bulk

📅 Day-of-Month Trend: A Steady Flow With an End-of-Month Dip
Daily sales remained largely stable across the month. Quantity and amount followed a consistent, slightly fluctuating trend—indicative of steady demand rather than spike-based shopping.
However, towards the very end of the month, there was a sudden dip. This could be due to:

![Image](https://github.com/user-attachments/assets/49921d10-338c-4e2a-9a0f-d3388fa93495)

Stock-out issues
Reduced store traffic
Customers finishing monthly purchases earlier

Understanding this dip could help optimize future stocking or promotions.
🎯 Customer Segmentation Filters Add More Depth
The dashboard provides filters by:

Month
Manager
Gender
Size

These filters allow pinpoint analysis—for instance, identifying which manager drives best results, or how male vs female customers differ in buying patterns.



🧾 Detailed Explanation of the Grocery Sales Dashboard
Your dashboard provides a 360‑degree view of grocery sales performance, broken down by product, store, profession, and daily trends, with slicers to filter by month, manager, gender, and size.
Let’s go section by section.



🟩 1. Break-Down by Product Category
This section compares quantity sold and sales amount across six product categories.
Insights:
Snacks

Quantity: 35,260
Amount: ₹1,54,408
Snacks is one of the top-performing categories. High quantity and high revenue show strong, steady demand.

Drinks

Quantity: 54,464
Amount: ₹1,54,325
This category sells the highest quantity of all items—often a fast-moving essential. Revenue is nearly equal to Snacks.

Jelly

Quantity: 30,147
Amount: ₹1,06,246
Despite being a niche product, it generates significant revenue. Customers may be buying premium jelly varieties.

Chocolates and Biscuits

Chocolates: 19,750 qty | ₹56,409
Biscuits: 9,868 qty | ₹63,799
Though biscuits sell less in volume, their revenue is higher than chocolates—indicating higher unit price or bulk packs.


Category Summary

Top Product by Revenue: Snacks & Drinks
Top Product by Quantity: Drinks
Emerging Product: Jelly
Lowest Performing: Biscuits

![Image](https://github.com/user-attachments/assets/f5c1481b-04bc-4009-8287-fd60c241fdd6)


🟩 2. Break-Down by Store
This chart shows how each store contributes to total sales.
Top Performers


Westend:

Qty: 18,308
Amt: ₹64,068
Consistently high in both metrics → strong customer base.



Southwest, Southie & Northwest:
All have sales close to ₹68,000 range, indicating stable performance.


Mid-performing Stores

Northeast & Northampton:
Revenue around ₹65,000–68,298.

Lowest Performer

Eastman:
Qty: 18,035
Amt: ₹68,651
Surprisingly, amount is higher despite lower quantity → high-value items sold here.

Store Summary
Almost all stores perform closely, suggesting:

Similar customer profiles
Standard pricing strategy
No major regional drop-offs

![Image](https://github.com/user-attachments/assets/74e52f2b-a50f-4a97-9a2e-88fbc99ea549)


🟩 3. Break-Down by Profession
This analysis shows which profession generates the most sales.
Self-Employed – Highest Contributor

Quantity: 45,375
Amount: ₹1,62,150
They form the strongest customer base. Possibly due to flexible timings and bulk purchases.

Retired Professionals – High Value

Quantity: 34,890
Amount: ₹1,25,704
Excellent revenue contribution—this group may shop more frequently.

Unemployed

Quantity: 23,349
Amount: ₹83,142
Moderate buying power but steady contribution.

Salaried

Quantity: 22,826
Amount: ₹82,892
Matches unemployed group—indicating controlled spending.

Professional

Quantity: 22,868
Amount: ₹83,199
Balanced segment, neither high nor low.

Profession Summary

Top by Revenue: Self-employed
Top by Loyalty: Retired
Balanced Segments: Salaried & Professional

![Image](https://github.com/user-attachments/assets/49b96b52-3967-41d4-a3ae-4ff26887b7f6)


🟩 4. Break-Down by Day of Month
This line chart shows daily sales trend for both:

Quantity Sold
Sales Amount

Trend Observations:

Sales remain consistently steady throughout the month.
A few small spikes indicate either:

Weekend buying
Payday influence
Promotions


There is a sharp drop towards the end of the month, possibly due to:

Out-of-stock issues
Customers completing monthly shopping early
Lower store traffic



Trend Summary
Your business enjoys a stable daily flow, meaning no extreme peaks or low days—great for inventory and forecasting.

![Image](https://github.com/user-attachments/assets/99c1a8b7-c58a-47f8-a30f-ba63a12985d6)
![Image](https://github.com/user-attachments/assets/89103f23-25cf-45df-abf1-6f0369ab4476)
![Image](https://github.com/user-attachments/assets/d9758031-ab29-455f-8f4f-cdb7e9a767c2)

🟩 5. Filters (Right Panel)
These slicers help users refine insights:
Month Name Slicer

Covers all months from January to December.
Allows month-on-month analysis.

Manager Filter

Cynthia
Jackie
Sam
Allows performance comparison of stores under each manager.

Size Filter

Large
Medium
Small
Useful for analyzing how product pack sizes impact sales.

Gender Filter

Male
Female
Helps understand gender-based buying patterns.



🧩 Data Modeling Explanation (Star Schema Model)


![Image](https://github.com/user-attachments/assets/756dd39c-0676-41c9-a31e-dc24ed06ef67)
![Image](https://github.com/user-attachments/assets/e89ebb9e-da0d-4816-82c0-0f697620c0df)
![Image](https://github.com/user-attachments/assets/37252ed2-410e-4d65-a6cf-c07bf01e8fc1)

Your dataset follows a Star Schema, which is the recommended structure for Power Pivot / Power BI dashboards.

In this model:

Sales table = Fact table
Customers, Products, Stores, Calendar = Dimension tables

The Fact table stores transactional data.
The Dimension tables provide descriptive context.

This structure improves: ✔ Performance
✔ Filtering
✔ Slice-and-dice analysis
✔ Data accuracy



📌 1. Fact Table: Sales

The Sales table contains the actual transactions. This includes:

Customer ID
Product ID
Store ID
Date
Quantity sold
Sales amount

It is the center of the model and connects to all other tables.



📌 2. Dimension Tables

🟦 a. Customers Table

Contains customer-related information:

Customer ID
Name
Gender
Profession
Size

This helps you analyze sales based on: ✔ Gender
✔ Profession
✔ Customer segmentation

🔗 Relationship:

Customers[Customer ID] (Primary Key)
→ Sales[Customer ID] (Foreign Key)

This forms a one-to-many relationship:

One customer → many sales

This allows filtering by customer attributes.



🟩 b. Products Table

Contains product information:

Product ID
Category
Subcategory
Product Name

🔗 Relationship:

Products[Product ID] (Primary Key)
→ Sales[Product ID] (Foreign Key)

Again, a one-to-many relationship:

One product → many sales entries

This enables category-level analysis like: ✔ Snacks vs Drinks performance
✔ High-value vs low-value products



🟧 c. Stores Table

Contains store details:

Store ID
Store Name
Region
Manager

🔗 Relationship:

Stores[Store ID]
→ Sales[Store ID]

Helps you analyze: ✔ Region-wise sales
✔ Manager-wise performance
✔ Store comparison



🟨 d. Calendar Table

A powerful dimension for time-based analysis.
Contains:

Full date
Day
Month
Month name
Year
Week number

🔗 Relationship:

Calendar[Date]
→ Sales[Date]

This allows: ✔ Daily trends
✔ Monthly comparison
✔ Time-series analysis



⭐ 3. Why Star Schema?

The Star Schema ensures:

Cleaner model: Each dimension connects only to the fact table
Faster calculations: Reduces ambiguity in DAX
Better filtering: Slicers work seamlessly
Scalable design: Easily add new dimensions



🧠 4. How Filters Flow in Your Model

Filter direction is from: ➡ Customer → Sales
➡ Products → Sales
➡ Stores → Sales
➡ Calendar → Sales

Which means:

If you select Male, only the sales associated with male customers appear
If you select Drinks, only drink-related transactions display
If you select Westend, only that store’s sales appear
If you select March, only March sales are shown



🎯 5. Final Relationship Summary

Dimension Table
Customers
Products
Stores
Calendar

This is a textbook example of a Star Schema with the Sales table at the center.
