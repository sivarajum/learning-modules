# Data Warehousing Guide

## Table of Contents
1. [Introduction](#introduction)
2. [Components](#components)
3. [Related Systems](#related-systems)
   - [Operational Databases](#operational-databases)
   - [Data Marts](#data-marts)
4. [Variants](#variants)
   - [ETL](#etl)
   - [ELT](#elt)
5. [Benefits](#benefits)
6. [History](#history)
7. [Data Organization](#data-organization)
   - [Facts](#facts)
   - [Dimensional vs Normalized Approach](#dimensional-vs-normalized-approach)
8. [Design Methods](#design-methods)
   - [Bottom-Up Design](#bottom-up-design)
   - [Top-Down Design](#top-down-design)
   - [Hybrid Design](#hybrid-design)
9. [Characteristics](#characteristics)
10. [Options](#options)
    - [Aggregation](#aggregation)
    - [Virtualization](#virtualization)
11. [Architecture](#architecture)
12. [Evolution in Organization Use](#evolution-in-organization-use)

## Introduction
A data warehouse is a system for reporting and data analysis, core to business intelligence. It stores current and historical data optimized for analysis, reports, and insights.

```mermaid
graph TD
    A[Operational Systems] --> B[Data Warehouse]
    B --> C[Reporting]
    B --> D[Analysis]
    B --> E[Insights]
```

## Components
Includes source systems, data integration technology, architectures for storage, tools for users, metadata, data quality, and governance processes.

```mermaid
graph TD
    A[Source Systems] --> B[Data Integration]
    B --> C[Storage Architectures]
    C --> D[Tools]
    D --> E[Metadata]
    E --> F[Governance]
```

## Related Systems

### Operational Databases
Optimized for data integrity and transaction speed using normalization and ER models. Fast insert/update, but complex for analytics.

```mermaid
graph TD
    A[Operational DB] --> B[OLTP]
    B --> C[Fast Transactions]
    B --> D[Normalized]
```

### Data Marts
Simple data warehouses focused on single subjects or areas. Built and controlled by departments.

```mermaid
graph TD
    A[Data Mart] --> B[Single Subject]
    A --> C[Departmental]
    A --> D[Subset of Warehouse]
```

## Variants

### ETL
Extract, transform, load: Staging, integration, access layers. Cleansed data loaded into warehouse.

```mermaid
graph LR
    A[Extract] --> B[Transform]
    B --> C[Load]
    C --> D[Warehouse]
```

### ELT
Extract, load, transform: Data loaded first, then transformed inside warehouse.

```mermaid
graph LR
    A[Extract] --> B[Load]
    B --> C[Transform]
    C --> D[Warehouse]
```

## Benefits
Integrate data from sources, mitigate lock contention, maintain history, improve quality, present consistently, restructure for performance.

```mermaid
graph TD
    A[Benefits] --> B[Integrate Data]
    A --> C[Maintain History]
    A --> D[Improve Quality]
    A --> E[Better Performance]
```

## History
From 1980s business data warehouse by IBM. Inmon and Kimball approaches. Evolution through tools and methodologies.

```mermaid
timeline
    1980s : Business Data Warehouse
    1990s : Inmon, Kimball
    2000s : Data Vault, Anchor Modeling
    2010s : Cloud, Big Data
```

## Data Organization

### Facts
Values or measurements, aggregated to higher levels.

```mermaid
graph TD
    A[Raw Facts] --> B[Aggregated Facts]
    B --> C[Higher Levels]
```

### Dimensional vs Normalized Approach

#### Dimensional Approach
Uses star schema, facts and dimensions. Easier for queries, but harder to maintain integrity.

```mermaid
graph TD
    A[Dimensional] --> B[Star Schema]
    B --> C[Facts]
    B --> D[Dimensions]
```

#### Normalized Approach
Follows normalization rules, subject areas. Easier to add data, harder for queries.

```mermaid
graph TD
    A[Normalized] --> B[3NF]
    B --> C[Subject Areas]
    B --> D[Joins]
```

## Design Methods

### Bottom-Up Design
Data marts first, then integrated into warehouse.

```mermaid
graph TD
    A[Data Marts] --> B[Integrate]
    B --> C[Warehouse]
```

### Top-Down Design
Normalized enterprise model, then data marts from warehouse.

```mermaid
graph TD
    A[Enterprise Model] --> B[Warehouse]
    B --> C[Data Marts]
```

### Hybrid Design
Ensemble approach, normalized with dimensional marts.

```mermaid
graph TD
    A[Hybrid] --> B[Normalized Core]
    A --> C[Dimensional Marts]
```

## Characteristics
Subject-oriented, integrated, time-variant, nonvolatile.

```mermaid
graph TD
    A[Subject-Oriented] --> B[Business Focus]
    C[Integrated] --> D[Consistent]
    E[Time-Variant] --> F[Historical]
    G[Nonvolatile] --> H[Read-Only]
```

## Options

### Aggregation
Data aggregated at different levels for analysis.

```mermaid
graph TD
    A[Aggregation] --> B[Roll-Up]
    A --> C[Drill-Down]
```

### Virtualization
Data remains in original locations, virtual access established.

```mermaid
graph TD
    A[Virtualization] --> B[Original Locations]
    A --> C[Real-Time Access]
```

## Architecture
Hardware, software, data resources for functionality. Phases modified for organization needs.

```mermaid
graph TD
    A[Hardware] --> B[Software]
    B --> C[Data Resources]
    C --> D[Phases]
```

## Evolution in Organization Use
Offline operational, offline warehouse, on-time, integrated data warehouse.

```mermaid
timeline
    Stage 1 : Offline Operational
    Stage 2 : Offline Warehouse
    Stage 3 : On-Time
    Stage 4 : Integrated
```</content>
<parameter name="filePath">/Users/sivarajumalladi/Documents/GitHub/LearningBot/14-TechStack/DataPipelines/guide.md
