# Healthcare Claims Analytics Pipeline

An end-to-end healthcare analytics and reporting pipeline built using Snowflake, SQL, AWS S3, Python, Excel, and Power BI. The project demonstrates automated data ingestion, transformation, validation, dimensional modeling, and dashboard reporting for healthcare claims datasets.

## Project Overview

This project simulates a production-style healthcare claims processing system designed to handle patient and insurance claim records efficiently. The pipeline automates ingestion from cloud storage, validates incoming data, performs incremental updates, and prepares analytical datasets for reporting and business intelligence.

The system focuses on:

* Automated healthcare claims ingestion
* Incremental data processing
* Data quality validation
* Reporting-ready dimensional models
* Operational analytics and dashboard reporting

## Technologies Used

* Snowflake
* SQL
* AWS S3
* Python
* MS Excel
* Power BI
* Snowpipe
* Streams & Tasks
* SCD Type 2
* Data Warehousing Concepts

## Key Features

### Automated Data Ingestion

* Configured Snowpipe for continuous ingestion from AWS S3.
* Processed incoming healthcare claims and patient records automatically.

### Incremental Data Processing

* Implemented Streams and Tasks for CDC (Change Data Capture).
* Automated processing of new and updated claim records.

### Data Validation & Quality Checks

* Applied SQL validation rules to detect invalid, duplicate, and incomplete records.
* Logged rejected records for monitoring and troubleshooting.

### Dimensional Modeling

* Built SCD Type 2 dimensional models for patient history tracking.
* Designed fact and dimension tables optimized for reporting and analytics.

### Reporting & Analytics

* Prepared structured datasets for dashboard reporting.
* Created Power BI reports and KPI dashboards for healthcare claims analysis.
* Used Excel for data validation, reporting support, and business analysis.

## Project Workflow

1. Upload healthcare datasets to AWS S3
2. Auto-ingest data into Snowflake using Snowpipe
3. Capture incremental changes with Streams
4. Process transformations using Tasks and SQL procedures
5. Validate and clean records
6. Update dimensional and fact tables
7. Generate reporting datasets and dashboards

## Dataset Includes

* Patient records
* Insurance claims data
* Claim status information
* Validation and monitoring logs

## Business Use Cases

* Healthcare claims monitoring
* Fraud and duplicate claim detection
* Reporting and KPI tracking
* Operational analytics
* Patient data management

## Skills Demonstrated

* Data Engineering
* SQL Query Optimization
* Data Cleaning & Transformation
* ETL Pipeline Development
* Cloud Data Warehousing
* Reporting & Dashboarding
* Healthcare Data Analytics
* Business Intelligence

## Future Enhancements

* Real-time dashboard integration
* Advanced fraud detection using Machine Learning
* Automated alerting system for failed validations
* API integration for healthcare systems
* Role-based analytics dashboards


## Conclusion

This project demonstrates practical experience in building scalable healthcare data pipelines and analytics workflows using modern cloud data engineering and reporting technologies. It highlights strong capabilities in SQL, Snowflake, data validation, ETL processing, and business intelligence reporting.
