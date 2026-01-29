# Agentic MLOps Starter Repo

This repository provides the scaffolding for the Production Monitoring & Retraining project.

## Structure
- data/baseline_data.csv — baseline distribution for drift detection
- data/feedback/ — folder for new human-labeled data
- src/monitor.py — implement PSI/KS drift detection
- src/retrain.py — implement challenger model training
- .github/workflows/retrain.yml — CI/CD pipeline skeleton

## Setup
1. Create a virtual environment
2. Install dependencies: `pip install -r requirements.txt`
3. Configure MLflow tracking URI
4. Run drift detection and retraining scripts
