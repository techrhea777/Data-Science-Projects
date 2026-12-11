# 🏅 2020 Summer Olympics Medal Analysis | Excel Power Query

## Project Overview

This project demonstrates the use of Microsoft Excel and Power Query to extract, clean, transform and visualise medal data for all participating countries and delegations listed in the 2020 Summer Olympics medal table.

The data was extracted directly from Wikipedia using web scraping techniques and transformed into a structured, analysis-ready dataset.

The project focuses on comparing medal counts across countries and calculating the percentage of gold medals relative to each country's total medal count.

## Project Objectives

- Extract Olympic medal data directly from Wikipedia.
- Clean and transform raw web data.
- Handle missing values and inconsistent formatting.
- Calculate gold medal percentages across countries.
- Compare countries based on medal performance.
- Create meaningful data visualisations.
- Develop a refreshable data pipeline.

## Tools and Technologies

- Microsoft Excel
- Power Query Editor
- Web Scraping
- ETL (Extract, Transform, Load)
- Data Cleaning
- Data Transformation
- Data Visualisation

## Data Source

[Wikipedia – 2020 Summer Olympics Medal Table](https://en.wikipedia.org/wiki/2020_Summer_Olympics_medal_table)

## Dataset Description

| Column | Description |
|---|---|
| Rank | Country or delegation ranking |
| Country | Country or Olympic delegation name |
| Gold | Number of gold medals won |
| Silver | Number of silver medals won |
| Bronze | Number of bronze medals won |
| Total | Total number of medals won |
| Gold Percentage | Percentage of total medals that are gold |

## Data Cleaning and Transformation

The following steps were performed using Power Query Editor:

1. **Web Scraping:** Imported the medal table from Wikipedia using the From Web connector in Excel.
2. **Promote Headers:** Used the first row as column headers.
3. **Rename Columns:** Renamed the NOC column to Country.
4. **Replace Values:** Removed unwanted asterisk characters from the Country column.
5. **Handle Missing Values:** Applied the Fill Down function to populate null values in the Rank column.
6. **Data Type Conversion:** Converted Gold, Silver, Bronze and Total columns to whole numbers.
7. **Calculated Column:** Created a new column by dividing Gold by Total.
8. **Percentage Formatting:** Changed the calculated column's data type to Percentage.
9. **Filter Data:** Removed the overall totals row to prevent double-counting.
10. **Rename Dataset:** Renamed the Power Query dataset to Medals.
11. **Load Data:** Loaded the cleaned and transformed dataset into Excel using Close & Load.

## Calculated Metric

### Gold Medal Percentage

Gold Medal Percentage = (Gold Medals / Total Medals) × 100

This metric enables comparison of the proportion of gold medals won by each country relative to its total medal count.

In Power Query, Gold was divided by Total, and the resulting column was formatted as a percentage.

## Data Visualisation

An Excel chart was created using the Country and Gold columns to visualise gold medal performance across countries.

The visualisation enables:

- Comparison of gold medal counts across countries.
- Identification of leading countries by gold medal count.
- Understanding of medal distribution.
- Clear presentation of Olympic medal performance.

## Dynamic Data Refresh

A refreshable connection was established between Wikipedia and Microsoft Excel using Power Query.

If the medal table is updated on Wikipedia, the Excel dataset can be refreshed using the Refresh or Refresh All option.

All previously applied data cleaning and transformation steps are automatically executed again, provided the source table structure remains compatible.

## Project Workflow

Wikipedia Data Source → Web Scraping → Power Query → Data Cleaning → Data Transformation → Calculated Metrics → Excel → Data Visualisation

## Skills Demonstrated

- Web scraping and data extraction
- Extract, Transform and Load (ETL)
- Data cleaning and preprocessing
- Missing value handling
- Data transformation
- Data type management
- Calculated columns and percentage analysis
- Comparative data analysis
- Excel data visualisation
- Refreshable data pipelines

## Conclusion

This project demonstrates the practical application of Excel and Power Query in extracting and transforming publicly available web data into meaningful insights.

By analysing the 2020 Summer Olympics medal table across countries, the project showcases essential data analytics skills, including web scraping, data preparation, calculated metrics, visualisation and repeatable data processing.
