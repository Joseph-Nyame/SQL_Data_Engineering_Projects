# Data Warehouse and Mart Build: Productuib ETL Pipeline


An end to end data engineering pipeline that transforms rae csv files from google cloud storage into a normalized star schema data warehouse, then builds analytical marts


![Data Pipeline Architecture](../img/Pipeline.png)

## Executive Summary

- **pipeline scope:** build a complete **ETL pipeline** from csvsto star schema warehouse to analytical marts
- **data modelling:** designed a **star schema** with fact tables , dimensions and bridge tables for many-to-many relationships
- **ETL Deployment:** implemented **extract, transform, load** processes with idempotent operations and data quality checks
-**Mart Architecture:** created **specialized data marts** (flat, skills ,priority ) with additive measures and incremental update patterns 

## Problem and Context

**Challenge:** Data teams need a single source of truth system, data warehouse to enable consistent , reliable analysis accross the organization. Additionally, specialized data mart are required to optimize resources by pre aggregating data for specific business use cases, reducing query complexity and improving performance for common analytical patterns

**Solution:** End to End ETL pipeline that extracts csvs from cloud storage, normalizes them into a star schema warehouse(seperating facts from dimensions) and creates specialized data marts optimized for specific use cases (flat queries,skill demand analysis,priority role tracking)


## Tech Stack

-**Query engine:** Duckdb for fast OLAP-style analytical queries 

-**Language:** SQL (DDL for schema design,DML for data loading and transformation)

-**Data Model** Star schema with fact + dimension + bridge tables

-**Development** VScode for SQL editing + terminal for duckdb

**Storage** Google cloud storage for source CSV files


## Pipeline Architecture

![Data Pipeline Architecture](../img/Pipeline.png)
The pipeline transforms job posting CSVs from google cloud storage into a normalized star schema data warehouse, then builds a specialized analytical data marts, BI tools (Excel, power BI ,tableau,python )consume from both the warehouse and marts



## Data Analysis Techniques
