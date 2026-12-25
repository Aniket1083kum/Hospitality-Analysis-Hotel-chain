Hospitality Analysis: Hotel Chain

 Synopsis:

AtliQ Grands is a well-established hospitality company that owns multiple five-star hotels across India. The company has operated in the industry for 20 years and is known for its luxury and business hotels.

PROBLEM STATEMENT

AtliQ Grands owns multiple five-star hotels across India. They have been in the hospitality industry for the past 20 years. Due to strategic moves from other competitors and ineffective decision-making in management, AtliQ Grands are losing its market share and revenue in the luxury/business hotels category.

Objective: To provide AtliQ Grands with insights from their historical data to regain their market share and revenue.

SKILLS that I have learnt:

· Multiple complex DAX formulas

· Calculated columns

· Data Extraction, Cleaning, and Transformation (ETL)

· Data Modelling

· Data Visualization


DATA SOURCING_

The dataset used for this analysis was collected from the "Code Basics" website. I have uploaded the Zip files.

1. dim_date
2. dim_hotels
3. dim_rooms
4. fact_aggregated_bookings
5. fact_bookings 


DATA TRANSFORMATION:

✅ Data Loading and Power Query Documentation:

Create a folder in Power BI Desktop and store all the CSV files related to the hospitality challenge. Open a Power BI file, and in "Get Data", select the option " Folder " and browse through the folder containing CSV files. Then go to Transform data to expand each and every dataset. Now, duplicate the data source 4 times and in each one, expand one dataset by clicking on the "Binary" option. Also, rename the tables accordingly.

✅ Power Query steps for tables:

 📌dim_date:
 Remove the column 'day_type' we are deleting this because we got a feedback from the mock dashboard review that Friday and Saturday are considered as weekends in the industry and not sunday. But In our datasets, saturday and sunday are considered
as weekends. So we delete this column and re-create day_type using calculated columns.
dim_rooms The column names are not captured here. We need to select the "Use First Row as Headers" option.


__DATA MODELLING__
![Data_model_Hotel](https://github.com/LavanyaVishwakarma/powerbi_1/assets/120155873/a1403f07-2cbf-49b1-943f-98dd094c259c)


✅ BUILDING DAX:

📌Calculated Column:
1- Our first calculated column is to get the number from the week_no column of dim_date into week_number and the formula is :
week_number = WEEKNUM(dim_date[date])

2- Our Second Calculated column to get day_type from the dim_date table. So, as we know in the hospitality domain, weekdays are Sunday to Thursday and weekends are Friday and Saturday. So, the formula to get day_type.

Formula:
var wkd = WEEKDAY(dim_date[date])
return if(wkd>5,"Weekend","Weekday")


✅ MEASURES:

📌 Revenue : To get the total revenue_realized : formula : Revenue = SUM(fact_bookings[revenue_realized]) : and the table is fact_bookings.

📌 Total Bookings: To get the total number of bookings that happened: 

Formula :
Total Bookings = COUNT(fact_bookings[booking_id]): the table is fact_bookings.

There are 26 measures. To check the details of all measures, visit metrics_list.xlxs


✅ DASHBOARDING:

✔️ Atliq Hospitality Preview 1:
 
 <img width="619" height="378" alt="Hospitality Analysis – Hotel chain(Dashboard)Screenshot1" src="https://github.com/user-attachments/assets/779cc541-e4ff-475e-8d6d-24e7b7703af8" />


✔️  Atliq Hospitality Preview 2:
 
 <img width="745" height="335" alt="Revenue   Occupancy contribution(Screenshot2)" src="https://github.com/user-attachments/assets/c2c38934-0ec6-4993-a60d-db567cb0d5ae" />


 ✔️ Atliq Hospitality Preview 3:
  
  <img width="743" height="337" alt="Revenue By Properties(Screenshot3)" src="https://github.com/user-attachments/assets/f1d8c0d8-f15f-4fcb-98a9-e5e67224a8c6" />

 
✅ INSIGHTS

* Mumbai generates the highest revenue (669 M), followed by Bangalore, Hyderabad, and Delhi.
* AtliQ Exotica performs better compared to all 7 types of properties with 320 Million in revenue, rating 3.62, occupancy percentage 57 and cancellation rate as 24.4%.
* AtliQ Bay has the highest occupancy of 66%.
* Week 24 recorded the highest revenue among all, which is 139.6 million.
* Delhi tops both in occupancy and rating, followed by Hyderabad, Mumbai, and Bangalore.
* AtliQ lost around 298 million in cancellations.
* Elite-type rooms have the most booking and as well higher cancellation rate.


 🔗 Links

Linkedin: https://www.linkedin.com/in/aniket-kumar-a7508128a/





