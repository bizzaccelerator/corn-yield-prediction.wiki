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

## I. How to Reproduce the Infrastructure

1. Clone the repo:

```bash
git clone https://github.com/bizzaccelerator/corn-yield-prediction.git
cd mlops-gcp-infra/
```

2. Move to infrastructure directory:

```bash
cd mlops-gcp-infra/
```

3. Manually create a bucket for terraform backend storage:
- Go to [Google Cloud Storage](https://console.cloud.google.com/storage/)
- Select _create bucket_.
> - Save the name choosen. Be careful to select the correct region for your bucket.
- Click on _create_.

4. Initialize Terraform:
```python
terraform init  #write the name of the bucket previously created.
```

5. Preview the changes:
```bash
terraform plan -var-file="variables.tfvars"
```

6. Apply the infrastructure:
```bash
terraform apply -var-file="variables.tfvars" -auto-approve
```
### This will provision:

- GCS bucket for data and model artifacts.
- Cloud SQL (Postgres) instance for metadata.
- Cloud Run service – MLflow (mlflow) with Docker image from /modules/mlflow.
- Cloud Virtual Machine – Kestra (kestra) with automated migration script.
- Cloud Run service – Evidently UI (evidently-ui) for monitoring dashboards.
- IAM roles and service accounts for each service.

### Destruction of resources

In case the project is no longer needed, use this command:
```bash
terraform destroy -var-file="variables.tfvars" -auto-approve
```

## II. How to Test the Deployment

- Storage (GCS):
```bash
gsutil ls gs://<your-bucket-name>
```

- Database (Cloud SQL PostgreSQL):
```bash
gcloud sql instances describe <instance-name>
gcloud sql connect <instance-name> --user=postgres
```

- Cloud Run Services:
```bash
gcloud run services list --region=<region>
```
Then, you should see a list like this:
![terminal](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/gcloud_run_terminal_response.jpg)


