# Vertex AI Guide

## Table of Contents
- [Introduction](#introduction)
- [Features](#features)
- [AutoML](#automl)
- [Custom Training](#custom-training)
- [Model Deployment](#model-deployment)
- [MLOps](#mlops)
- [Integration](#integration)

## Introduction
Vertex AI is Google's unified machine learning platform on Google Cloud Platform. Provides tools for building, deploying, and managing ML models.

```mermaid
graph TD
    A[Vertex AI] --> B[AutoML]
    A --> C[Custom Training]
    A --> D[Model Deployment]
    A --> E[MLOps]
    A --> F[Integration with GCP]
```

## Features
End-to-end ML lifecycle: data preparation, model training, evaluation, deployment, monitoring.

```mermaid
flowchart LR
    A[Data Prep] --> B[Training]
    B --> C[Evaluation]
    C --> D[Deployment]
    D --> E[Monitoring]
```

## AutoML
Automated machine learning for tabular, image, text, video data. No coding required.

```mermaid
stateDiagram-v2
    [*] --> Data Upload
    Data Upload --> AutoML Training
    AutoML Training --> Model Generation
    Model Generation --> [*]
```

## Custom Training
Support for custom models with TensorFlow, PyTorch, scikit-learn, XGBoost. Managed notebooks, training jobs.

```mermaid
mindmap
  root((Custom Training))
    ::icon(fa fa-cogs)
    TensorFlow
    PyTorch
    Scikit-learn
    XGBoost
    Managed Notebooks
    Training Jobs
```

## Model Deployment
Online and batch prediction. Model registry, versioning, endpoints.

```mermaid
flowchart TD
    A[Trained Model] --> B[Model Registry]
    B --> C[Versioning]
    C --> D[Endpoints]
    D --> E[Predictions]
```

## MLOps
Pipelines with Vertex Pipelines, experiments tracking, model monitoring for drift.

```mermaid
graph TD
    A[MLOps] --> B[Vertex Pipelines]
    A --> C[Experiments]
    A --> D[Model Monitoring]
    D --> E[Drift Detection]
```

## Integration
Integrates with BigQuery, Cloud Storage, Dataflow, AI Platform (legacy).

```mermaid
pie title Integrations
    "BigQuery" : 25
    "Cloud Storage" : 25
    "Dataflow" : 25
    "AI Platform" : 25
```
