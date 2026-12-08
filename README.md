## Flight Demand Intelligence: Analysing Airline Capacity, Route Dynamics & Customer Booking Behaviour
Project Summary

Airlines continuously balance route profitability, seat utilisation, customer demand, and booking channel effectiveness. Understanding where passengers travel, when demand increases, and how customers book flights is essential for improving commercial performance and operational planning.

This project investigates 50,000 airline flight records using SQL and Python to uncover demand patterns across airlines, routes, seasons, and customer booking channels.

Rather than focusing solely on flight activity, the analysis evaluates how demand is distributed throughout the airline network and how booking behaviour contributes to overall seat demand.

The project demonstrates an end-to-end analytics workflow including database exploration, SQL business analysis, data aggregation, visualisation, and insight generation.

## Business Scenario

Imagine you are working as a Junior Data Analyst within an airline commercial planning team.

Management wants answers to several strategic questions:

Which airlines are generating the greatest seat demand?
Which routes consistently attract the highest booking volumes?
During which periods does demand peak?
Which customer booking channels contribute most to airline sales activity?

Addressing these questions can support:

Capacity planning
Revenue optimisation
Marketing investment decisions
Customer acquisition strategies
Seasonal scheduling decisions

## Analytical Objectives

The project focuses on four key areas of airline demand intelligence.

1. Airline Demand Assessment

Evaluate airline performance using:

Flight-record volume
Total booked seats

The objective is to determine whether operational activity aligns with passenger demand.

2. Route Demand Analysis

Identify routes that attract the highest booking volumes and compare demand concentration across international route networks.

The objective is to highlight potential priority routes for capacity allocation.

3. Travel Seasonality Analysis

Investigate monthly and seasonal demand patterns to understand:

Demand fluctuations
Peak travel periods
Seasonal booking trends

The objective is to support resource planning and scheduling decisions.

4. Booking Channel Intelligence

Assess how customers interact with different booking channels:

Website
Mobile App
Travel Agent
Corporate Booking

The objective is to understand channel contribution and customer purchasing behaviour.

## Technology Stack

Category	Technology
Database	SQLite
Query Language	SQL
Programming Language	Python
Data Manipulation	Pandas
Visualisation	Matplotlib
Statistical Graphics	Seaborn
Version Control	Git & GitHub

## Dataset Overview

The analysis uses a dataset containing 50,000 flight records.

The data includes:

Airline information
Origin airport
Destination airport
Aircraft type
Seat capacity
Booked seats
Flight duration
Ticket pricing
Cabin class
Booking channel
Customer loyalty indicators
Weather conditions
Economic indicators
Occupancy metrics
Important Note

Each row represents a flight record.

The data does not represent individual passengers or separate ticket purchases.

Therefore:

Flight-record counts should not be interpreted as passenger counts.
Seat demand is evaluated using the booked seats metric.

## Project Workflow

Raw Flight Dataset
        │
        ▼
Data Validation & Exploration
        │
        ▼
SQLite Database Creation
        │
        ▼
SQL Business Analysis
        │
        ▼
Data Aggregation
        │
        ▼
Python Analysis
        │
        ▼
Visualisation
        │
        ▼
Business Insights & Recommendations

## Repository Structure

Flight-Demand-Revenue-Analytics/
 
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

## Key Insights

Airline Demand Leaders

Analysis revealed notable differences between airline activity and demand generation.

Key Observation
Emirates recorded the highest number of flight records.
United generated the highest volume of booked seats.

Business Interpretation

High operational activity does not automatically translate into higher passenger demand.

Evaluating both metrics provides a more comprehensive view of performance.

## Route Network Demand

Several routes consistently accumulated the largest booking volumes.

High-Demand Routes
Los Angeles → Bangkok
Sydney → Dubai
Dubai → London
Toronto → Amsterdam
Tokyo → Los Angeles
Business Interpretation

These routes may represent important commercial corridors where capacity and pricing strategies deserve closer evaluation.

## Seasonal Travel Patterns

Demand varied significantly throughout the year.

Monthly Demand
July generated the highest booked-seat demand.
December recorded the second-highest demand.
Seasonal Demand
Autumn produced the highest booked-seat volume.
Summer recorded the highest number of flight records.
Business Interpretation

Operational activity and passenger demand are not always aligned.

Airlines may benefit from combining both indicators when planning schedules and fleet allocation.

Customer Booking Behaviour

Digital channels dominated booking activity.

Booking Channel Performance
Booking Channel	Flight Records	Total Booked Seats
Website	22,347	4,678,435
App	14,982	3,141,863
Agent	7,606	1,601,378
Corporate	5,065	1,060,952
Business Interpretation

The Website and Mobile App generated the majority of demand, highlighting the strategic importance of digital booking experiences.

Example SQL Analysis
SELECT
    airline,
    COUNT(*) AS flight_records,
    SUM(booked_seats) AS total_booked_seats
FROM flight_demand
GROUP BY airline
ORDER BY total_booked_seats DESC;

This query ranks airlines based on total booked-seat demand rather than operational activity alone.

## Business Recommendations

Capacity Planning

Prioritise continuous monitoring of booked-seat demand alongside flight activity when making network planning decisions.

Route Optimisation

Evaluate high-demand routes for opportunities involving:

Additional frequencies
Larger aircraft deployment
Revenue optimisation initiatives
Seasonal Scheduling

Leverage historical demand trends to improve:

Fleet allocation
Crew scheduling
Marketing campaigns
Digital Channel Strategy

Given the dominance of Website and App bookings, airlines should continue investing in digital customer experiences and conversion optimisation.

## Skills Demonstrated

SQL
Aggregation
Filtering
Grouping
Sorting
Business query development
Python
Data loading
Data transformation
Data aggregation
Analytical reporting
Visualisation
Bar charts
Comparative analysis
Insight communication
Analytics
Exploratory Data Analysis (EDA)
Business intelligence
Trend identification
Data storytelling
Professional Skills
Analytical thinking
Business interpretation
Documentation
GitHub portfolio development

## Project Limitations

Findings are based solely on the provided dataset.
Results should not be interpreted as real-world airline market performance.
The project identifies patterns and associations rather than causal relationships.
Each record represents a flight rather than an individual customer transaction.
About the Author

Sadiat Fadipe

Aspiring Data Analyst with interests in:

Business Intelligence
SQL Analytics
Data Visualisation
Commercial Analytics
Aviation and Transportation Data

Tools Used: SQL, SQLite, Python, Pandas, Matplotlib, Seaborn

## Conclusion

This project demonstrates how structured analytics can transform raw airline operational data into actionable business intelligence.

Using SQL for data exploration and Python for analytical reporting, the project highlights how demand patterns, route dynamics, seasonality, and customer booking behaviour can support more informed commercial and operational decision-making.
