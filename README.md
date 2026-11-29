# Analyzing-the-Impact-of-Recession-on-Automobile-Sales
Data visualization and dashboards project - Part of IBM Data Analyst course <br>
[Project Overview](https://www.coursera.org/learn/python-for-data-visualization/supplement/kwqQF/final-project-overview) <br>
[IBM Data Analyst Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-analyst)

## Scenario:
**Data Visualization** <br>
You have been hired by XYZAutomotives as a data scientist. Your first task is to analyze the historical data and give the company directors insights on how the sales were affected during times of recession. You will provide a number of charts/plots to visualize the data and make it easy for the directors to understand your analysis. <br> <br>
**Creating dashboards and adding customizations to the dashboards** <br>
The directors of XYZAutomobiles have requested a dashboard to be developed so they can drill into the data in more detail for specific years or by different categories. Your second task is to create a suitable dashboard and add in user interactions so that the directors can select the data they want to review without the need to request new plots.

## About the dataset
The data used in this lab has been artificially created. No real data has been used.
In this assignment, there are various questions for analyzing data to understand the historical trends in automobile sales during recession periods.
- recession period 1 - year 1980
- recession period 2 - year 1981 to 1982
- recession period 3 - year 1991
- recession period 4 - year 2000 to 2001
- recession period 5 - year end 2007 to mid 2009
- recession period 6 - year 2020 -Feb to April (Covid-19 Impact)

## Data Description
The dataset includes the following variables:
- Date: The month end date of sales observation.
- Recession: A binary variable indicating recession period; 1 means it was recession, 0 means it was normal.
- Automobile_Sales: The number of vehicles sold during the period.
- GDP: The per capita GDP value in USD.
- Unemployment_Rate: The monthly unemployment rate.
- Consumer_Confidence: A synthetic index representing consumer confidence, which can impact consumer spending and automobile purchases.
- Seasonality_Weight: The weight representing the seasonality effect on automobile sales during the period. This variable represents the seasonal effect on automobile sales for a given month. In the automobile industry, sales often fluctuate throughout the year due to seasonal patterns—for example, sales may increase during the festive season or year-end promotions, and decrease during off-peak months like post-holiday winter periods. 
A value greater than 1 indicates higher-than-average sales expected for that month due to seasonal trends (e.g., holiday season or new model launches). 
A value less than 1 suggests lower-than-average sales due to seasonal slowdowns. A value around 1 means the season has neutral or average effect on sales.
- Price: The average vehicle price during the period.
- Advertising_Expenditure: The advertising expenditure of the company.
- Vehicle_Type: The type of vehicles sold; SuperMiniCar, SmallFamilyCar, MediumFamilyCar, ExecutiveCar, Sports.
- Competition: The measure of competition in the market, such as the number of competitors or market share of major manufacturers.
- Month: Month of the observation extracted from Date.
- Year: Year of the observation extracted from Date.

By examining various factors mentioned above from the dataset, the aim is to gain insights into how recessions impact automobile sales for the company.

## This Project is completed in 2 Parts:
### Part 1: Create visualizations using Matplotlib, Seaborn & Folium
**Objective** <br>
The objective of this part of the Final Assignment is to analyze the historical trends in automobile sales during recession periods. The goal is to provide insights into how the sales of XYZAutomotives, a company specializing in automotive sales, were affected during times of recession.
In this lab I created visualizations using Matplotlib, Seaborn, Pandas.

### Part 2: Create Dashboard using Plotly and Dash
**Objective** <br>
The objective of this part of the Final assignment is to create dashboards to contain my plots and charts and to provide the directors with the ability to select a particular report or a period of time so they can discuss the data in detail.
In this lab I created dashboards using Dash and Plotly and then added user-interactions to my dashboards.
- Part 1: Create Visualizations using Matplotlib, Seaborn & Folium
- Part 2: Create Dashboard using Plotly and Dash
