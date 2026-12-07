## Flight Demand & Booking Channel Analytics
## Project Overview
This project explores airline flight demand and booking channel performance using SQL and Python. It analyses a dataset containing 50,000 flight records to identify patterns in airline activity, route demand, seasonal travel and booking channel performance.

The objective is to demonstrate how data analytics can transform raw flight data into meaningful business insights that support airline planning, commercial decision-making and operational strategy.

The project combines SQL-based data exploration and aggregation with Python-based analysis and visualisation.

## Business Objectives
The analysis addresses four key business questions:

Airline Performance: Which airlines have the highest flight-record volume and total booked seats?

Route Demand: Which origin-to-destination routes have the highest booked-seat demand?

Seasonal Demand: Which months and seasons have the highest flight activity and booked-seat demand?

Booking Channel Performance: Which booking channels account for the highest flight-record volume and total booked seats?

## Tools and Technologies
SQL (SQLite): Data exploration, aggregation, filtering and business analysis.

DB Browser for SQLite: Database inspection and execution of SQL queries.

Python: Data analysis and visualisation.

Pandas: Data loading, grouping and aggregation.

Matplotlib: Data visualisation.

Seaborn: Visual presentation of analytical results.

GitHub: Project documentation, version control and portfolio presentation.

## Dataset Description
The dataset contains 50,000 flight records with information covering:

Airline and aircraft details

Flight origins and destinations

Route distance and duration

Seat capacity and booked seats

Ticket prices and ticket classes

Flight dates and seasonal indicators

Booking channels and booking types

Customer loyalty indicators

Weather and economic indicators

Flight occupancy and overbooking indicators

The dataset is used to explore airline demand patterns and booking channel performance.

Important: Each row represents a flight record. The number of flight records should not be interpreted as the number of individual passengers or individual ticket transactions.

## Project Structure
Flight-Demand-Revenue-Analytics/
│
├── data/
│   ├── flight_demand.csv
│   └── flight_demand.db
│
├── sql/
│   ├── 01_database_exploration.sql
│   ├── 02_airline_analysis.sql
│   ├── 03_route_demand.sql
│   └── 04_seasonal_demand.sql
│
├── scripts/
│   └── booking_channel_analysis.py
│
├── visualisations/
│   ├── 05_booking_channels.png
│   └── q5_booking_channels.csv
│
├── README.md
└── requirements.txt
## Key Findings
1. Airline Performance
United recorded the highest total booked seats, with 1,540,456 seats across 7,340 flight records.

Emirates recorded the highest number of flight records, with 7,350 records.

This demonstrates why airline performance should be assessed using multiple indicators rather than flight-record volume alone.

2. Route Demand
Among the displayed query results, Los Angeles–Bangkok recorded the highest booked-seat demand, with 1,056,012 booked seats across 5,000 flight records.

Other high-demand routes included:

Sydney–Dubai

Dubai–London

Toronto–Amsterdam

Tokyo–Los Angeles

These findings identify routes that may deserve closer attention when evaluating capacity allocation and commercial opportunities.

3. Seasonal Demand
July recorded the highest monthly booked-seat demand, with 1,004,956 booked seats.

December followed with 1,003,349 booked seats.

At the seasonal level, Autumn recorded the highest total booked seats, with 2,969,562 seats.

However, Summer recorded the highest number of flight records. This distinction highlights the importance of analysing both flight activity and booked-seat demand.

4. Booking Channel Performance
The Python analysis identified the Website as the leading booking channel.

Booking Channel	Flight Records	Total Booked Seats
Website	22,347	4,678,435
App	14,982	3,141,863
Agent	7,606	1,601,378
Corporate	5,065	1,060,952
The Website accounted for the highest flight-record volume and booked-seat total, followed by the App.

This suggests that digital booking channels are important areas for continued commercial attention.

## Business Recommendations
Based on the analysis:

Airline Performance: Airlines should monitor both flight activity and booked-seat demand when evaluating performance and planning capacity.

Route Planning: Routes with consistently high booked-seat demand should receive attention during capacity and scheduling decisions.

Seasonal Planning: Historical monthly and seasonal demand patterns can support better scheduling and resource allocation.

Digital Booking Strategy: Airlines should continue evaluating their website and mobile application booking channels to understand customer booking behaviour and identify opportunities for improvement.

## How to Run This Project
Step 1: Download or Clone the Repository
Download this repository to your computer or clone it using Git:

git clone https://github.com/YOUR-USERNAME/flight-demand-revenue-analytics.git
Replace YOUR-USERNAME with your GitHub username.

Step 2: Explore the SQLite Database
Open data/flight_demand.db using DB Browser for SQLite.

Navigate to the Execute SQL tab to run the queries contained in the sql folder.

Start with:

01_database_exploration.sql

02_airline_analysis.sql

03_route_demand.sql

04_seasonal_demand.sql

Step 3: Set Up Python
Ensure Python is installed on your computer.

Open a terminal in the main project folder and install the required libraries:

py -m pip install -r requirements.txt
Step 4: Run the Python Analysis
Execute:

py scripts/booking_channel_analysis.py
The script will analyse booking channel performance and automatically generate the following outputs inside the visualisations folder:

05_booking_channels.png

q5_booking_channels.csv

## Project Limitations
The analysis reflects the information available in the supplied dataset.

Each row represents a flight record, not an individual passenger booking.

The findings describe patterns in the dataset and should not automatically be interpreted as actual industry-wide airline performance.

The analysis identifies associations and patterns; it does not establish causation.

## Skills Demonstrated
SQL querying and data aggregation

SQLite database exploration

Data cleaning and preparation

Exploratory Data Analysis (EDA)

Python data analysis

Data visualisation

Business insight generation

Analytical storytelling

GitHub project documentation

## Conclusion
This project demonstrates how SQL and Python can be combined to investigate airline demand, route performance, seasonal travel patterns and booking channel activity.

By translating raw flight records into structured analysis and actionable observations, the project showcases practical data analytics skills relevant to business intelligence, commercial analytics and data analyst roles.

Project: Flight Demand & Booking Channel Analytics
Tools: SQL, SQLite, Python, Pandas, Matplotlib, Seaborn
Author: Kayode Alatise
Portfolio: GitHub Profile
