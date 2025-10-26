# Asteroid Risk Tracker

A data pipeline and machine learning system for detecting and tracking asteroid risk levels using NASA's Near-Earth Object (NEO) data.

## Project Structure

This project follows a modular architecture with clear separation of concerns:

```
asteriod-risk-tracker/
├── airflow/                    # Orchestration layer
│   ├── dags/                   # Airflow DAG definitions
│   │   ├── neo_ingest_dag.py   # Data ingestion pipeline
│   │   └── model_train_dag.py  # Model training pipeline
│   └── logs/                   # Airflow execution logs
│
├── src/                        # Core application code
│   ├── ingestion/              # Data ingestion modules
│   ├── processing/             # Data transformation and feature engineering
│   ├── reporting/              # Analytics and reporting utilities
│   └── utils/                  # Shared utility functions
│
├── notebooks/                  # Experimental and exploratory work
│   └── model_prototype.ipynb   # Model development and prototyping
│
├── docker-compose.yml          # Container orchestration configuration
├── requirement.txt             # Python dependencies
└── README.md                   # Project documentation
```

## Architecture Overview

### Separation of Concerns

**Orchestration Layer (airflow/)**
- Manages workflow scheduling and task dependencies
- Coordinates data ingestion and model training pipelines
- Provides monitoring and logging capabilities

**Application Layer (src/)**
- `ingestion/`: Handles data extraction from external APIs and sources
- `processing/`: Implements data cleaning, transformation, and feature engineering
- `reporting/`: Generates analytics, visualizations, and reports
- `utils/`: Contains reusable helper functions and configurations

**Development Layer (notebooks/)**
- Exploratory data analysis
- Model experimentation and prototyping
- Ad-hoc analysis and visualization

**Infrastructure Layer**
- Docker Compose for containerized deployment
- Environment configuration for consistent development and production environments

## Getting Started

1. Install dependencies:
```bash
pip install -r requirement.txt
```

2. Start the Airflow environment:
```bash
docker-compose up -d
```

3. Access the Airflow UI at `http://localhost:8080`

## Workflow

1. **Data Ingestion**: The `neo_ingest_dag` pulls asteroid data from NASA's API
2. **Processing**: Raw data is cleaned and transformed into features
3. **Model Training**: The `model_train_dag` trains risk prediction models
4. **Reporting**: Generate insights and risk assessments
