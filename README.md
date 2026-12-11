# Analyzing Retail Price Trends in Malaysia Using Apache Spark and Kafka

## Project Overview

This project analyses retail price trends in Malaysia using the PriceCatcher dataset. It applies Apache Spark and PySpark for large-scale data processing, cleaning, integration and analytics. Spark MLlib is used for machine learning, while Apache Kafka and Spark Structured Streaming demonstrate simulated real-time data processing. Power BI is used to develop interactive dashboards for presenting the analytical findings.

## Project Objectives

1. Analyse retail price differences across products and retail locations in Malaysia.
2. Examine daily and monthly retail price trends to identify price changes over time.
3. Identify retail locations offering lower prices for selected products.

## Technologies Used

- Python and PySpark
- Apache Spark and Spark MLlib
- Apache Kafka
- Spark Structured Streaming
- Hadoop Distributed File System (HDFS)
- Power BI
- Jupyter Notebook
- Docker

## Repository Structure

```text
DCS650-Project/
│
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_kafka_spark_streaming.ipynb
│   ├── 03_data_preprocessing.ipynb
│   ├── 04_data_analytics.ipynb
│   └── 05_powerbi_visualization.ipynb
│
├── powerbi_data/
│   ├── anomaly_summary/
│   ├── daily_trends/
│   ├── location_comparison/
│   ├── monthly_trends/
│   ├── overall_summary/
│   ├── premise_analysis/
│   ├── price_anomalies/
│   ├── state_analysis/
│   └── top_products/
│
├── Malaysia_Retail_Price_Dashboard.pbix
├── .gitignore
└── README.md
```

## Dataset

This project uses three datasets from the Department of Statistics Malaysia (DOSM), published through the Malaysia Government Open Data Portal.

| Dataset | Description | Source |
|---|---|---|
| PriceCatcher | Retail price records containing dates, premise codes, item codes and prices. | [View Dataset](https://data.gov.my/data-catalogue/pricecatcher) |
| Item Lookup | Product names, units of measurement, item groups and categories. | [View Dataset](https://data.gov.my/data-catalogue/lookup_item) |
| Premise Lookup | Premise names, addresses, premise types, states and districts. | [View Dataset](https://data.gov.my/data-catalogue/lookup_premise) |

**Data Coverage:** January 2023 – December 2026 (December 2026 data available up to 6 December 2026).

**Final Integrated Dataset:** 102,249,528 records after data cleaning, integration and validation.

The raw datasets are not included in this repository due to their large file sizes. The exported CSV datasets used for the Power BI dashboard are included in the `powerbi_data` directory.

## Project Implementation

The project consists of the following implementation stages:

1. **Data Inspection:** Examining the original datasets and assessing their data quality.
2. **Kafka and Spark Structured Streaming:** Implementing a simulated real-time data pipeline using historical PriceCatcher records.
3. **Data Preprocessing:** Cleaning, transforming and integrating the PriceCatcher, Item Lookup and Premise Lookup datasets.
4. **Data Analytics and Machine Learning:** Performing retail price analysis, trend analysis, anomaly detection and machine learning experiments using PySpark.
5. **Power BI Dashboard:** Preparing analytical datasets and developing interactive dashboards to present retail price statistics, product comparisons, price trends, anomalies and retail location comparisons.

## Dashboard

The Power BI dashboard presents the main analytical findings through two report pages, covering:

- Overall dataset statistics and key performance indicators.
- Top 10 products by average price.
- Average retail prices by state and premise type.
- Daily and monthly price trends.
- Detected price anomalies.
- Retail location price comparisons.

The Power BI report is available in `Malaysia_Retail_Price_Dashboard.pbix`.
