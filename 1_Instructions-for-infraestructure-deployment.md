# ☁️ MLOps GCP Infrastructure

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

## How to Reproduce the Infrastructure

1. Clone the repo:

```bash
git clone https://github.com/<your-org>/mlops-gcp-infra.git
cd mlops-gcp-infra/
```

2. Initialize Terraform:
```bash
terraform init
```

3. Preview the changes:
```bash
terraform plan -var-file="variables.tfvars"
```

4. Apply the infrastructure:
```bash
terraform apply -var-file="variables.tfvars" -auto-accept
```

