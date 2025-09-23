# ☁️ MLOps GCP Infrastructure: Deploying Your Production-Ready Environment

### Building Your Cloud-Native ML Platform

With your prerequisites complete and dataset analyzed, it's time to build the core infrastructure that will power your MLOps operations. This section focuses on deploying a robust, scalable, and secure GCP infrastructure designed specifically for machine learning workloads.

**What You'll Accomplish**
By the end of this section, you'll have a fully functional MLOps infrastructure on Google Cloud Platform that includes:

- Secure networking with proper VPC configuration and firewall rules
- Data storage solutions optimized for ML workflows
- Compute resources for training and serving models
- Monitoring and logging for observability and troubleshooting
- CI/CD pipelines for automated deployments and testing
- IAM policies following security best practices

**Infrastructure-as-Code Approach**
All infrastructure components are defined using Terraform, ensuring your environment is:

- Reproducible: Deploy identical environments across development, staging, and production
- Version-controlled: Track changes and roll back when needed
- Auditable: Maintain clear documentation of your infrastructure evolution
- Scalable: Easily modify resources as your ML workloads grow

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

Take your time with each step, as a properly deployed foundation will support all your future machine learning operations seamlessly.

## I. How to Reproduce the Infrastructure

Step-by-step instructions to deploy the complete MLOps infrastructure using Terraform. This includes environment preparation, configuration customization, and deployment execution with verification steps to ensure everything is working correctly.

```
mlops-gcp-infra /
|- main.tf
|- variables.tf
|- outputs.tf
|- modules /
|  |- gcs/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |- mlflow/
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |  |- mlflow-server/
|  |  |  |- cloudbuild.yml
|  |  |  |- Dockerfile
|  |  |  |- entrypoint.sh
|  |  |  |- requirements.txt
|  |- kestra /
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |  |- startup-script.sh
|  |  |- deploy-kestra-automated.sh
|  |- monitoring /
|  |  |- main.tf
|  |  |- variables.tf
|  |  |- outputs.tf
|  |  |- evidently-app /
|  |  |  |- Dockerfile
|  |  |  |- cloudbuild.yaml
|  |  |  |- requirements.txt
|  |  |  |- .dockerignore
```

1. Clone the repo:

```bash
git clone https://github.com/bizzaccelerator/corn-yield-prediction.git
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
- Cloud Run service – MLflow (mlflow==3.2.0) with Docker image from /modules/mlflow.
- Cloud Virtual Machine – Kestra (kestra==0.23.9) with automated migration script.
- Cloud Run service – Evidently UI (evidently==0.7.9) for monitoring dashboards.
- IAM roles and service accounts for each service.

### Destruction of resources

In case the project is no longer needed, use this command:
```bash
terraform destroy -var-file="variables.tfvars" -auto-approve
```

## II. How to Test the Deployment

Comprehensive testing procedures to validate your infrastructure deployment. You'll learn to verify connectivity, test service integrations, validate security configurations, and run end-to-end health checks to confirm your environment is production-ready.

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

- IAM:
```bash
gcloud iam service-accounts list
```
