# Mobile Sales Analytics Dashboard | Power BI
An interactive Power BI project for exploring mobile sales performance across time, cities, customer ratings, brands and mobile models.

Project overview
The dashboard is designed to help users explore sales performance through key performance indicators, time trends, weekday patterns, customer-rating distribution and geographical sales analysis. Year and Month slicers allow users to filter the report across multiple years.

Tools and techniques
- Microsoft Power BI Desktop
- Power Query / data preparation 
- DAX measures
- Calendar table and date relationships
- Interactive report slicers and visual-level tooltips
Data source
- Dataset name: [Mobile Sales Data]
- Original URL: [https://www.youtube.com/watch?v=KdC5R7oPCAI&t=24866s]

Dashboard features
1. KPI cards for Total Sales, Total Quantity, Transactions and Average PPU.
2. Customer Rating Distribution shown as a column chart.
3. Monthly Quantity Sold and Monthly Revenue trend charts.
4. Day-wise sales analysis with weekdays sorted in calendar order.
5. Geographical bubble map with city-level sales and hover tooltips.
6. Year and Month slicers driven by a dedicated Calendar table.

Data model
A dedicated Calendar table was created from the minimum and maximum dates in Sales_Data[Date]. It is related to Sales_Data using a one-to-many, single-direction relationship from Calendar[Date] to Sales_Data[Date]. The Calendar table is marked as the date table. Year and Month slicers use fields from this table.
DAX examples
Calendar table:
Calendar = CALENDAR(
    MIN('Sales_Data'[Date]),
    MAX('Sales_Data'[Date])
)

Calendar columns:
Year = YEAR('Calendar'[Date])
Month = FORMAT('Calendar'[Date], "MMM")
Month Number = MONTH('Calendar'[Date])
Year Month = FORMAT('Calendar'[Date], "YYYY-MM")
Year Month Sort = YEAR('Calendar'[Date]) * 100 + MONTH('Calendar'[Date])

Highest city sales: 
Highest City Sales = MAXX(
    VALUES('Sales_Data'[City]),
    [Total Sales]
)

Lowest city sales:
Lowest City Sales = MINX(
    FILTER(
        VALUES('Sales_Data'[City]),
        NOT ISBLANK([Total Sales])
    ),
    [Total Sales]
)
These two city measures return the highest and lowest sales amounts among cities in the current filter context. They do not return the city names.

Limitations and further analysis
The current dataset review does not establish city population or total addressable market. Therefore, city revenue should not be interpreted as market penetration or population-adjusted performance. A separate, reliable population or market-size dataset would be needed for that analysis.

Customer rating counts show the distribution of ratings, but the dataset review did not identify written customer reviews. The counts alone do not explain why customers gave a particular rating.
