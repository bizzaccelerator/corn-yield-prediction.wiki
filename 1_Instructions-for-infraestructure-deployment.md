☁️ MLOps GCP Infrastructure

This page contains Terraform code to deploy the infrastructure for the MLOps project on Google Cloud Platform (GCP).

It provisions:

- **Cloud Storage (GCS)**: for datasets, models, and artifacts.
- **Cloud SQL (PostgreSQL)**: metadata storage for MLflow, Kestra, and monitoring.
- **Cloud Run services:**
> - mlflow → experiment tracking & model registry.
> - kestra → workflow orchestration.
> - evidently-ui → model monitoring dashboards.
- **IAM roles & service accounts** for secure access.
- **Networking configuration** to expose services.

