# Analyzing Retail Price Trends in Malaysia Using Apache Spark and Kafka

## Project Overview

This project analyses retail price trends in Malaysia using the PriceCatcher dataset. It uses Apache Spark and PySpark for data processing and analytics, Spark MLlib for machine learning, and Apache Kafka with Spark Structured Streaming to demonstrate simulated real-time data streaming.

## Objectives

1. Analyse retail price differences across products and locations in Malaysia.
2. Examine daily and monthly price trends.
3. Identify retail locations offering lower prices for selected products.

## Technologies Used

- Python and PySpark
- Apache Spark and Spark MLlib
- Apache Kafka
- Spark Structured Streaming
- HDFS
- Jupyter Notebook
- Docker

## Repository Structure

```text
DCS650-Project/
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_kafka_spark_streaming.ipynb
│   ├── 03_data_preprocessing.ipynb
│   └── 04_data_analytics.ipynb
├── .gitignore
└── README.md
```

## Dataset

The project uses PriceCatcher, Item Lookup and Premise Lookup datasets from the Department of Statistics Malaysia (DOSM).

Dataset source: https://open.dosm.gov.my/

**Note:** Raw and processed datasets are not included because of their large file sizes.

## Project Implementation

- Data inspection and preprocessing
- Data cleaning and integration
- Retail price analysis and visualization
- Machine learning for price prediction
- Simulated real-time streaming using Kafka and Spark Structured Streaming
