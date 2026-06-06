# 04: End-to-End ML Pipeline - Churn Prediction

## Overview
Comprehensive ML pipeline from data ingestion to real-time prediction API. Integrates BigQuery, Pub/Sub, Vertex AI, and monitoring - demonstrating enterprise-scale data engineering and MLOps capabilities.

## Key Features
- Real-time data streaming with Pub/Sub
- Automated feature engineering pipeline
- Vertex AI model training and deployment
- REST API with real-time scoring
- CI/CD integration with GitHub Actions
- Containerized deployment

## Tech Stack
- Google Cloud (BigQuery, Pub/Sub, Vertex AI)
- Apache Spark for data processing
- Python with scikit-learn, MLflow
- Flask/FastAPI for API
- Docker, Kubernetes
- GitHub Actions for CI/CD

## Architecture
```mermaid
graph TB
    A[Pub/Sub Stream] --> B[Data Processing]
    B --> C[BigQuery Warehouse]
    C --> D[Feature Engineering]
    D --> E[Vertex AI Training]
    E --> F[Model Deployment]
    F --> G[API Gateway]
    G --> H[Real-time Predictions]
    I[Monitoring] --> F
```

## Getting Started
1. Set up GCP infrastructure
2. Configure data pipelines
3. Train and deploy model
4. Test API endpoints

## Success Criteria
- Real-time predictions <1 second
- Model accuracy >82%
- Automated pipeline operations
- Comprehensive monitoring

## Repository Structure
```
├── src/
│   ├── ingestion/     # Data streaming
│   ├── processing/    # Feature engineering
│   ├── training/      # Model development
│   ├── serving/       # API deployment
│   └── monitoring/    # Performance tracking
├── pipelines/         # CI/CD workflows
├── infrastructure/    # Terraform configs
├── tests/             # Quality assurance
└── docs/             # Documentation
```

## Learning Outcomes
- Enterprise ML pipeline design
- Real-time data processing
- Cloud-native ML operations
- Production deployment practices

## Business Impact
- Scalable customer analytics
- Automated decision making
- Real-time business intelligence
- Cost-effective ML operations

---
*Part of the 12-Month AI/Data Architect Transition Plan*