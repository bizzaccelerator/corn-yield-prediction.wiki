# 🚀 Get the project to life: Connecting Your Tools and having them running

### Bringing Your MLOps Components Together

Now that your GCP infrastructure is deployed and tested, it's time to orchestrate your machine learning workflows. This section focuses on configuring and using Kestra as your central workflow orchestrator, seamlessly connecting your experiment tracking, model registry, and monitoring components.

### Why This Architecture Works
This setup leverages the strengths of each platform:

- **Kestra on VM:** Provides persistent workflow execution with full control over compute resources and local storage
- **MLflow on Cloud Run:** Offers serverless scalability for experiment tracking with automatic scaling based on demand
- **Evidently on Cloud Run:** Delivers responsive monitoring dashboards that scale seamlessly with your model serving load

### The Power of Orchestrated MLOps
With Kestra orchestrating your workflows, you'll achieve:

- Automated ML Pipelines: From data preprocessing to model deployment
- Seamless Tool Integration: All components working together harmoniously
- Reliable Execution: Built-in retry logic and failure handling
- Audit Trail: Complete visibility into workflow execution history
- Scalable Operations: Handle multiple experiments and models simultaneously

## Ready to Orchestrate Your ML Workflows?

To access the available resources you can run the following instruction:
```bash
terraform output
```
Then, you will get an output like this from terminal:
![terminal_outputs](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/terraform_output.jpg)

## I. The Heart of Your ML Pipeline: Training, Deployment and Monitoring flows with Kestra

This section covers the essential workflows that transform your ML project from code to production. You'll create Kestra workflows for model training and deployment, then upload the supporting Python scripts that power these operations.

### Overview: What You'll Build
You're about to create the core automation that drives your MLOps pipeline:

**Training Workflow**

- **Data ingestion** from your configured sources
- **Feature engineering** and data preprocessing
- **Model training** with hyperparameter optimization
- **Experiment tracking** via MLflow integration
- Model validation and performance evaluation
- **Model registration** in MLflow registry

### Step 0: Set the information 

Before running the workflows, please register the following credentials:

![Secrets](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/kv_store.png)

### Step 1: Access Your Kestra Instance

Navigate to your Kestra orchestrator running on the Google VM you deployed earlier or clicking to the _"kestra_url"_ obtained in the ternimal above. The service running should look like this:

![kestra](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/services/kestra.png)

### Step 2: Create Workflow Definitions

Now, is the time to upload the [workflows](https://github.com/bizzaccelerator/corn-yield-prediction/tree/main/scripts/workflows). In order to create the workflows, you should copy and paste individual files using the _create_ button at `flow` section:

![create_workflow_illustration](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/services/workflow_creation.png)

Define your ML workflows using Kestra's YAML-based flow definitions as:

The `data_mlops_workflow_modular.yaml` runs the main flow. 

- Configure data source connections. Whether the original dataset from kaggle or the synthetic data from gcs. 
- Define training job parameters and resource requirements.
- Running the Training subflow - handles all model types.
- Running the Deployment subflow - handles comparison, registration, and deployment.

This main workflow is set in kestra as:

![main_workflow_topology](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_main_workflow.png)

The `Training subflow` is recruted by the main workflow to: 

- Set up MLflow experiment tracking integration.
- Train the model of interest.
- Implement model validation gates and approval processes.

This training subflow is set in kestra as:

![training_subflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_train_subflow.png)

The `Deployment subflow` is recruted by the main workflow to: 

- Create model promotion logic from registry.
- Configure deployment targets (staging/production).
- Creation of artifacts.
- Loading service artifacts into cloud.

This Deployment subflow is set in kestra as:

![deployment_subflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_deployment_subflow.png)

The `Monitoring workflow` runs the monitoring flow. This,

- Calls for model already in production.
- Creates reports in evidently.
- Compares performance of the system (dataset drift, model drift, etc.)
- Handles alerts. 

This Monitoring workflow is set in kestra as:

![monitoring_workflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/topology_monitoring_subflow.png)

### Step 3: Upload Supporting Python Scripts

Load the [Python files](https://github.com/bizzaccelerator/corn-yield-prediction/tree/main/scripts/support_scripts) that contain your actual ML logic and utility functions. 

## II. Experiment tracking and model registry service: MLFLow

Accessing the MLFLow service in google cloud run you will get:

![mlflow_ui](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/services/mlflow.png)

## III. Monitoring service: Evidently UI

Accessing the Evidently service in google cloud run you will get:

![evidently_ui](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/services/evidently.png)

## What's Next
Once your workflows are created and tested, you'll be able to:

- Trigger training jobs automatically based on data updates
- Deploy models with confidence using automated validation
- Monitor model performance and trigger retraining when needed
- Scale your ML operations across multiple models and environments
