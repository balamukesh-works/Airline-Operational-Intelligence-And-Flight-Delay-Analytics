# Airline Operational Intelligence & Flight Delay Analytics

**An end-to-end data analytics project examining US domestic airline operations, flight delays, airline performance, route efficiency, aircraft delay propagation, cancellations, and diversions.**

## 1. Project Overview

This project analyses **1,645,503 US domestic flight records** from the first quarter of 2025 (January–March) to identify operational inefficiencies, understand the major contributors to flight delays, compare airline performance, and derive actionable business insights.

The analysis uses the **Reporting Carrier On-Time Performance dataset** published by the US Department of Transportation's Bureau of Transportation Statistics (BTS).

The primary objective is to transform large-scale flight operational data into meaningful insights that can support better airline planning, delay management, resource allocation, and operational decision-making.

## 2. Dataset Overview

| Attribute | Details |
|---|---|
| Reporting Period | January–March 2025 |
| Geographic Coverage | US Domestic Flights |
| Total Flight Records | 1,645,503 |
| Prepared Dataset Columns | 114 |
| Unique Directional Routes | 5,914 |
| Data Source | Bureau of Transportation Statistics (BTS) |

## 3. Analytical Coverage

The project covers the following areas:

- Overall airline operational performance
- Monthly and temporal flight-delay patterns
- Airline performance comparison
- Airport and directional route analysis
- Delay contributor analysis
- Aircraft-level delay propagation
- Flight cancellation analysis
- Flight diversion analysis
- Business insights and operational weaknesses
- Data-driven business recommendations

## 4. Key Findings

### Flight Delay Contributors

- A total of **22,733,373 delay minutes** were recorded across the analysed delay categories.
- Late Aircraft delays accounted for **37.07%** of total delay minutes.
- Carrier-related delays contributed **34.25%**.
- Together, Late Aircraft and Carrier delays represented **71.32%** of total delay minutes.

### Airline Performance

- **OH** recorded the highest average departure delay among the compared airlines, at **21.09 minutes**.
- **YX** recorded a comparatively low average departure delay of **5.06 minutes**.
- Fair airline comparison considered carriers with at least **50,000 flight records**.

### Airport and Route Performance

- The analysis identified **5,914 unique directional routes**.
- ASE recorded the highest origin-airport departure-delay rate at **37.76%**.
- CRW recorded the highest destination-airport arrival-delay rate at **35.44%**.
- The qualifying ASE–ATL route recorded a delay rate of **53.33%**.

### Aircraft Delay Propagation

- **5,787 unique aircraft** were identified, of which **5,775 appeared in multiple flight records**.
- **1,182,268 potential same-aircraft turnarounds** were identified.
- Previous arrival delay and subsequent departure delay had a correlation of **0.487**.
- **15.11%** of matched turnarounds with a previous arrival delay greater than zero were followed by a departure delay of at least 15 minutes.

### Flight Cancellation Analysis

- **30,640 flights were cancelled**, representing **1.86%** of all analysed records.
- January recorded the highest monthly cancellation rate.
- Weather was the largest recorded cancellation category, accounting for **24,855 cancellations (81.12%)**.

### Flight Diversion Analysis

- **3,817 flights were diverted**, representing approximately **0.23%** of all analysed records.
- Of these, **3,205 reached their diversion destination**, while **612 did not**.

## 5. Business Problems Identified

The analysis highlights several operational challenges affecting airline efficiency and flight reliability:

1. **Aircraft Delay Propagation:** Delayed incoming aircraft can contribute to delays in subsequent departures.
2. **Carrier-Related Delays:** Carrier-related operational issues account for a substantial share of total delay minutes.
3. **Uneven Airline Performance:** Departure-delay performance varies across airlines.
4. **Airport and Route Inefficiencies:** Certain airports and routes experience comparatively higher delay rates.
5. **Weather-Related Disruptions:** Weather represents the largest recorded cancellation category.
6. **Operational Disruptions:** Cancellations and diversions create additional scheduling and resource-management challenges.

## 6. Business Recommendations & Proposed Solutions

The following recommendations translate the analytical findings into practical operational improvement strategies.

| Business Problem | Recommended Solution | Expected Business Benefit |
|---|---|---|
| Late Aircraft delays account for 37.07% of total delay minutes. | Improve aircraft rotation planning, monitor incoming aircraft, and introduce appropriate turnaround buffers. | Reduce delay propagation and improve departure punctuality. |
| Carrier delays contribute 34.25% of total delay minutes. | Strengthen crew scheduling, ground coordination, boarding processes, and operational resource allocation. | Reduce controllable delays and improve operational efficiency. |
| Airline departure-delay performance varies. | Establish airline-specific performance monitoring and investigate recurring operational bottlenecks. | Improve accountability and consistency in airline performance. |
| Certain airports and routes have elevated delay rates. | Prioritise operational monitoring, staffing, and resource planning at high-delay locations and routes. | Improve resource utilisation and route-level reliability. |
| Weather accounts for 81.12% of recorded cancellations. | Strengthen weather monitoring, disruption-response planning, passenger communication, and recovery scheduling. | Improve disruption preparedness and reduce the operational impact of adverse weather. |
| Previous aircraft arrival delays are associated with subsequent departure delays. | Introduce aircraft-level delay tracking and proactive turnaround recovery planning. | Improve aircraft utilisation and reduce the risk of consecutive flight delays. |
| Cancellations and diversions disrupt flight schedules. | Improve contingency scheduling, aircraft reassignment, passenger support, and recovery coordination. | Strengthen operational resilience and disruption management. |

### Implementation Priorities

1. **Delay Reduction:** Prioritise Late Aircraft and Carrier delays, which together account for **71.32%** of total delay minutes.
2. **Aircraft Turnaround Management:** Monitor incoming aircraft performance and improve coordination between consecutive flights.
3. **Targeted Operational Monitoring:** Focus on airlines, airports, and routes with comparatively high delay rates.
4. **Weather Preparedness:** Strengthen weather-response procedures and cancellation-recovery planning.
5. **Continuous Performance Evaluation:** Monitor departure delays, arrival delays, cancellation rates, and diversion outcomes to measure improvements over time.

## 7. Tools and Technologies

- **Programming Language:** Python
- **Development Environment:** Jupyter Notebook
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly

## 8. Repository Structure

```text
Airline-Operational-Intelligence/
│
├── Data/
│
├── notebooks/
│
├── reports/
│
├── visualizations/
│
├── README.md
│
└── requirements.txt
```

**Folder descriptions:**

- `Data/` – Dataset organization. Large raw and extracted data files are excluded from the GitHub repository.
- `notebooks/` – Jupyter notebooks containing the project's analytical work.
- `reports/` – Final project report.
- `visualizations/` – Generated charts and analytical figures.
- `README.md` – Project overview, findings, and business recommendations.
- `requirements.txt` – Python libraries required to reproduce the analysis.

## 9. Data Source

**Source:** US Department of Transportation – Bureau of Transportation Statistics (BTS)

**Dataset:** Reporting Carrier On-Time Performance

**Reporting Period:** January–March 2025

The original dataset can be accessed through the official BTS website:

https://www.transtats.bts.gov/

Large raw and extracted dataset files are not included in this repository to keep the project lightweight. Users can obtain the original data from the official source.

## 10. Conclusion

This project analysed **1,645,503 US domestic flight records** to evaluate airline operational performance and identify the major factors affecting flight reliability.

The findings show that **Late Aircraft and Carrier delays together account for 71.32% of total delay minutes**, highlighting the importance of improving aircraft turnaround coordination and carrier-related operational efficiency. Aircraft-level analysis also identified an association between previous arrival delays and subsequent departure delays.

Airline, airport, and route comparisons revealed differences in operational performance, while cancellation and diversion analysis highlighted the importance of stronger disruption preparedness and recovery planning.

The recommended improvements focus on aircraft rotation management, operational coordination, targeted performance monitoring, weather preparedness, and continuous evaluation of service reliability.

**By converting operational data into measurable insights and practical improvement strategies, this project demonstrates how data analytics can support better airline decision-making, reduce avoidable delays, improve resource utilisation, strengthen operational resilience, and enhance the overall passenger experience.**