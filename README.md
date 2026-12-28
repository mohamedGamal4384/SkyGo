# ✈️ SKYGO – Aviation Business Intelligence Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Analytics-4472C4)
![Power Query](https://img.shields.io/badge/Power%20Query-Data%20Transformation-5C2D91)
![HTML & CSS](https://img.shields.io/badge/HTML%20%26%20CSS-Custom%20Design-E34F26)
![Project](https://img.shields.io/badge/ROUTE-Graduation%20Project-orange)

An interactive Power BI dashboard designed to analyze airline industry performance through three main dimensions: **Network Scale, Passenger Reputation, and Operational Safety.**

The project combines aviation data to explore airline performance, identify industry patterns, compare active and defunct airlines, and translate analytical findings into meaningful business insights.

---

## 📌 Project Overview

**SKYGO – Aviation Business Intelligence** is a graduation project developed as part of the Data Analysis Diploma at ROUTE Academy.

The project aims to provide a broader understanding of the airline industry by analyzing three interconnected business dimensions:

- **Network Scale:** Understanding airline network size, route distribution, airport coverage, and fleet information.
- **Passenger Reputation:** Evaluating customer ratings, service quality, passenger satisfaction, and recommendation behavior.
- **Operational Safety:** Examining aviation incidents, fatalities, and safety patterns across airlines.

Beyond analyzing each dimension separately, the dashboard connects these perspectives through cross-lens analysis and a weighted **Airline Health Score**.

The main objective is to move beyond displaying aviation statistics and understand the business challenges, performance differences, and opportunities for improvement across the airline industry.

---

## 🎯 Business Questions

The dashboard was designed to answer the following business questions:

1. How is the global airline industry distributed in terms of active and defunct airlines?
2. Which airlines have the largest route networks, and how does their network coverage differ?
3. How do passenger ratings and service quality vary across airlines?
4. How did COVID-19 affect passenger satisfaction and airline reputation?
5. What are the major patterns behind aviation incidents and fatalities?
6. Are there noticeable differences in safety indicators between active and defunct airlines?
7. Does a larger airline network necessarily indicate better passenger reputation or operational safety?
8. Which airlines perform well across Network, Reputation, and Safety dimensions?
9. What factors influence passenger recommendations and overall travel experience?
10. Where can airlines improve their services and operational performance based on the analysis?

---

## 📊 KPIs & Metrics

The project includes several analytical indicators across its three main dimensions.

### Network Scale

| KPI | Description |
|---|---|
| Total Routes | Total number of recorded flight routes |
| Total Airlines | Number of airlines covered in the dataset |
| Total Airports | Number of airports included |
| Countries Covered | Geographic coverage of the airline network |
| International Routes % | Share of international routes |
| Unique City Pairs | Number of distinct city connections |
| Fleet & Equipment Coverage | Analysis of aircraft and equipment information |

### Passenger Reputation

| KPI | Description |
|---|---|
| Overall Rating | Average passenger rating |
| Total Reviews | Number of available passenger reviews |
| Cabin Staff Rating | Passenger evaluation of cabin staff |
| Ground Service Rating | Passenger evaluation of airport ground services |
| Wi-Fi Rating | Passenger evaluation of onboard connectivity |
| Recommendation Rate | Percentage of passengers recommending an airline |
| Value for Money | Passenger perception of service value relative to price |

### Operational Safety

| KPI | Description |
|---|---|
| Total Incidents | Number of recorded aviation incidents |
| Total Fatalities | Number of recorded fatalities |
| Crash Fatality Share | Share of fatalities associated with crashes |
| Event Type Distribution | Distribution of incidents by event category |
| Safety Trends | Changes in incidents and fatalities over time |
| Active vs. Defunct Safety | Comparison of safety indicators between airline groups |

### Airline Health Score

A weighted score was developed to combine the three analytical dimensions:

| Dimension | Weight |
|---|---:|
| Passenger Reputation | 40% |
| Operational Safety | 40% |
| Network Scale | 20% |

The score provides a combined comparison of airlines based on the available data. It is a project-specific decision-support indicator, not an official airline industry ranking.

---

## 🌍 Project Scope

The dashboard covers a broad range of airline industry data.

| Metric | Result |
|---|---:|
| Total Airlines | 12,188 |
| Active Airlines | 2,545 |
| Defunct Airlines | 9,643 |
| Recorded Routes | 59,627 |
| Airlines with Route Data | 350 |
| Airports | 2,983 |
| Countries | 222 |
| Airlines with Data Across All Three Dimensions | 90 |

The limited overlap between the three analytical dimensions is an important consideration when comparing airline performance. Not every airline has complete information across Network, Reputation, and Safety.

---

## 🧩 Data Model

The project uses a structured data model to connect the different aviation datasets and support analysis across multiple business dimensions.

The model brings together airline, route, airport, aircraft, passenger review, and safety-related information.

It also includes supporting tables to handle relationships between routes and equipment, as well as airport origin and destination information.

### Model Structure

![Model Structure](Dashboard%20Previews/Model%20Structure.png)

---

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| **Power BI** | Dashboard development and data visualization |
| **Power Query** | Data cleaning and transformation |
| **DAX** | Measures, calculations, and analytical logic |
| **Data Modeling** | Connecting aviation datasets and building analytical relationships |
| **HTML & CSS** | Custom dashboard interfaces and landing page design |
| **Microsoft Excel** | Working with source datasets |
| **GitHub** | Project documentation and version management |

---

## 🖼️ Dashboard Screenshots

The dashboard consists of 16 main views, covering the project introduction, executive overview, detailed analysis, and documentation.

### 1. Home & Landing Pages

Introductory pages designed to present the SKYGO project and provide navigation through the dashboard.

![Home Page](Dashboard%20Previews/P00%20Home.png)

![Landing Page](Dashboard%20Previews/P00%20Lending.png)

### 2. Executive Summary

A high-level overview of the airline industry, highlighting the main indicators and providing a starting point for deeper analysis.

![Executive Summary](Dashboard%20Previews/P01%20Executive%20Summary.png)

### 3. Passenger Reviews by Date

An overview of passenger review trends over time, helping identify changes in customer ratings and satisfaction.

![Reviews By Date Summary](Dashboard%20Previews/P02%20Reviews%20By%20Date%20Summary.png)

### 4. Network Overview

Exploring the global airline network, including routes, airlines, airports, and geographic coverage.

![Network Overview](Dashboard%20Previews/P03%20Network%20Overview.png)

### 5. Country Summary

Analyzing airline and airport distribution across countries to understand the geographic structure of the aviation industry.

![Country Summary](Dashboard%20Previews/P04%20Country%20Summary.png)

### 6. Passenger Reviews Analysis

A detailed analysis of passenger ratings, service quality, and customer experience across airlines and service categories.

![Reviews Analysis P1](Dashboard%20Previews/P05%20Reviews%20Analysis%20P1.png)

![Reviews Analysis P2](Dashboard%20Previews/P05%20Reviews%20Analysis%20P2.png)

### 7. Operational Safety Analysis

Examining aviation incidents, fatalities, and safety patterns to understand the distribution and development of operational risks.

![Safety Analysis](Dashboard%20Previews/P06%20Safety%20Analysis.png)

### 8. Airline Scorecard

A comparative view of airline performance using the weighted Airline Health Score and its three underlying dimensions.

![Airline Scorecard](Dashboard%20Previews/P07%20Airline%20Scorecard.png)

### 9. Airline Profile

A detailed airline-level view combining relevant network, reputation, and safety indicators.

![Airline Profile](Dashboard%20Previews/P08%20Airline%20Profile.png)

### 10. Airport & Route Explorer

An interactive exploration of airports and flight routes to understand airline connectivity and network distribution.

![Airport and Route Explorer](Dashboard%20Previews/P09%20Airport%20and%20Route%20Explorer.png)

### 11. Aircraft & Equipment Analysis

Exploring aircraft and equipment information and understanding how different aircraft types are used across airline networks.

![Aircraft and Equipment](Dashboard%20Previews/P10%20Aircraft%20and%20Equipment.png)

### 12. Traveller & Cabin Analysis

Analyzing passenger experience across different cabin classes and exploring how service expectations and ratings vary between travellers.

![Traveller and Cabin](Dashboard%20Previews/P11%20Traveller%20and%20Cabin.png)

### 13. Airline Lifecycle

Exploring airline launches and closures over time to understand industry growth, market changes, and airline survival.

![Airline Lifecycle](Dashboard%20Previews/P12%20Airline%20Lifecycle.png)

### 14. Safety Deep Dive

A deeper investigation into aviation incidents and fatalities, highlighting event categories and historical safety patterns.

![Safety Deep Dive](Dashboard%20Previews/P13%20Safety%20Deep%20Dive.png)

### 15. Risk vs. Reputation

Connecting operational safety indicators with passenger reputation to explore how these two dimensions relate to each other.

![Risk vs Reputation](Dashboard%20Previews/P14%20Risk%20vs%20Reputation.png)

### 16. Data Quality & Documentation

A dedicated view explaining data quality considerations, missing values, and important documentation notes that help interpret the analysis correctly.

![Data Quality and Documentation](Dashboard%20Previews/P15%20Data%20Quality%20and%20Documentation.png)

---

## 💡 Key Business Insights

The analysis revealed several important findings:

### 1. Airline Industry Structure

- The dataset includes 12,188 airlines, with 2,545 active and 9,643 defunct airlines.
- More than 4,000 airline launches were recorded during the 1990s and 2000s, highlighting significant periods of industry expansion.

### 2. Network Performance

- The analysis covers 59,627 routes across 350 airlines and 2,983 airports.
- Around 82.9% of recorded routes are shorter than 3,000 km.
- Ryanair recorded the highest number of routes among the airlines analyzed.

### 3. Passenger Reputation

- Average overall ratings declined from 5.60 before 2020 to 3.32 after 2020.
- The lowest recorded average was 2.77 in 2021.
- Wi-Fi and Ground Service were among the weakest service categories, highlighting opportunities to improve passenger experience.

### 4. Operational Safety

- Crashes accounted for 64.2% of recorded fatalities.
- The three largest event categories represented approximately 81% of fatalities.
- Recorded fatalities declined by around 68% when comparing the 2005–2009 and 2020–2024 periods.

### 5. Active vs. Defunct Airlines

- Active airlines accounted for approximately 83% of recorded routes.
- Defunct airlines represented approximately 33% of recorded accidents and 38% of fatalities.
- These differences show an association between airline status and safety indicators, but they do not establish a direct cause-and-effect relationship.

### 6. Cross-Lens Analysis

- A larger route network does not automatically mean higher passenger satisfaction or better safety indicators.
- Some airlines demonstrated strong network performance while receiving relatively low passenger ratings.
- Network Scale, Passenger Reputation, and Operational Safety should be evaluated together rather than treated as interchangeable measures.

---

## 💡 Business Recommendations

Based on the findings, the project highlights several areas where airlines may focus their improvement efforts:

- **Improve Passenger Experience:** Prioritize Wi-Fi and Ground Service improvements, as these categories recorded relatively low passenger ratings.
- **Review Service Quality:** Investigate the factors behind declining passenger satisfaction and identify opportunities to improve the overall travel experience.
- **Monitor Operational Risks:** Pay closer attention to recurring incident categories and the factors associated with aviation fatalities.
- **Balance Network Expansion:** Evaluate network growth alongside passenger satisfaction and operational safety rather than focusing on route numbers alone.
- **Use Data for Decision-Making:** Consider all three performance dimensions when comparing airlines and identifying areas that need attention.

These recommendations should be considered alongside data coverage and quality limitations, particularly where missing values were estimated.

---

## 🔎 Case Studies

The project also connects dashboard findings with real-world airline business situations:

| Airline | Business Topic |
|---|---|
| **United Airlines** | Reputation and customer experience |
| **Singapore Airlines** | Cabin class and passenger expectations |
| **Southwest Airlines** | Operational disruption and reputation |
| **AirAsia X** | COVID-19 impact and business survival |

These case studies help connect the analytical findings with actual challenges faced by airlines.

---

## ⚠️ Data Quality & Limitations

Data quality is an important part of interpreting the dashboard results.

- The three analytical dimensions do not have complete coverage for every airline. Only 90 airlines have available information across Network, Reputation, and Safety.
- Missing values were handled using different cleaning and imputation approaches where appropriate.
- Some Wi-Fi and Ground Service ratings were estimated through imputation. These results should therefore be interpreted with caution.
- A minimum review threshold was considered when comparing airline reputation to avoid relying on very limited review samples.
- Zero recorded incidents should not automatically be interpreted as proof that an airline has no safety risks.
- Differences between active and defunct airlines indicate associations in the available data, not necessarily causation.
- The Airline Health Score is a custom analytical indicator based on the selected dimensions and weights, not an official industry rating.

---

## 👤 Author

**Mohamed Gamal**

Data Analyst | Power BI | SQL | Excel | DAX | Data Visualization

- **GitHub:** [mohamedGamal4384](https://github.com/mohamedGamal4384)
- **LinkedIn:** [Mohamed Gamal](https://www.linkedin.com/in/mohamed-gamal-95ba65215/)

## 🙌 Acknowledgements

Special thanks to **ROUTE Academy** and our instructor **Hamdy Saied** for their guidance throughout the training, and to my teammate **Moataz Mohamed** for working together on this project.

---

#PowerBI #AviationAnalytics #BusinessIntelligence #DataAnalytics #DataVisualization
