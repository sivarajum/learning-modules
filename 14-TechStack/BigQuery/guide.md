# BigQuery Guide

## Table of Contents
1. [Introduction](#introduction)
2. [History](#history)
3. [Design](#design)
4. [Features](#features)
   - [Managing Data](#managing-data)
   - [Query](#query)
   - [Integration](#integration)
   - [Access Control](#access-control)
   - [Machine Learning](#machine-learning)
5. [References](#references)

## Introduction
BigQuery is a managed, serverless data warehouse product by Google, offering scalable analysis over large quantities of data. It is a Platform as a Service (PaaS) that supports querying using a dialect of SQL. It also has built-in machine learning capabilities. BigQuery was announced in May 2010 and made generally available in November 2011.

```mermaid
graph TD
    A[BigQuery] --> B[Serverless Data Warehouse]
    A --> C[SQL Dialect]
    A --> D[Machine Learning Built-in]
    B --> E[Scalable Analysis]
    E --> F[Large Data Quantities]
```

## History
BigQuery originated from Google's internal Dremel technology, which enabled quick queries across trillions of rows of data. The product was originally announced in May 2010 at Google I/O. Initially, it was only usable by a limited number of external early adopters due to limitations on the API. However, after the product proved its potential, it was released for limited availability in 2011 and general availability in 2012. After general availability, BigQuery found success among a broad range of customers, including airlines, insurance, and retail organizations.

```mermaid
timeline
    title BigQuery Timeline
    2010 : Announced at Google I/O
    2011 : Limited Availability
    2012 : General Availability
    2012+ : Adoption by Airlines, Insurance, Retail
```

## Design
BigQuery requires all requests to be authenticated, supporting a number of Google-proprietary mechanisms as well as OAuth.

```mermaid
graph LR
    A[User Request] --> B[Authentication]
    B --> C[OAuth / Google Mechanisms]
    C --> D[BigQuery Processing]
```

## Features

### Managing Data
Create and delete objects such as tables, views, and user-defined functions. Import data from Google Storage in formats such as CSV, Parquet, Avro or JSON.

```mermaid
graph TD
    A[Managing Data] --> B[Create/Delete Objects]
    B --> C[Tables]
    B --> D[Views]
    B --> E[User-Defined Functions]
    A --> F[Import Data]
    F --> G[Google Storage]
    G --> H[CSV]
    G --> I[Parquet]
    G --> J[Avro]
    G --> K[JSON]
```

### Query
Queries are expressed in a SQL dialect and the results are returned in JSON with a maximum reply length of approximately 128 MB, or an unlimited size when large query results are enabled.

```mermaid
graph LR
    A[Query Input] --> B[SQL Dialect]
    B --> C[Processing]
    C --> D[Results in JSON]
    D --> E[Max 128 MB or Unlimited]
```

### Integration
BigQuery can be used from Google Apps Script (e.g. as a bound script in Google Docs), or any language that can work with its REST API or client libraries.

```mermaid
graph TD
    A[Integration] --> B[Google Apps Script]
    B --> C[Bound Script in Google Docs]
    A --> D[REST API]
    A --> E[Client Libraries]
    E --> F[Any Language]
```

### Access Control
Share datasets with arbitrary individuals, groups, or the world.

```mermaid
graph TD
    A[Access Control] --> B[Share Datasets]
    B --> C[Individuals]
    B --> D[Groups]
    B --> E[World]
```

### Machine Learning
Create and execute machine learning models using SQL queries.

```mermaid
graph LR
    A[Machine Learning] --> B[Create Models]
    B --> C[SQL Queries]
    C --> D[Execute Models]
```

## References
- Official website: cloud.google.com/bigquery
- Wikipedia: BigQuery
