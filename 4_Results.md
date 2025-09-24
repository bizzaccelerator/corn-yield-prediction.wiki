# 📑 MLOps Results & Analytics: Showcasing Pipeline Performance

After running your Kestra workflows, this section presents the comprehensive results from your automated ML pipeline. Here you'll find evidence of successful model training, deployment, and ongoing monitoring through integrated dashboards and reports.

### Results Architecture Overview
Your MLOps pipeline generates insights across three interconnected platforms:

- **Kestra Execution Logs:** Workflow performance, task completion times, and pipeline reliability metrics
- **MLflow Experiments:** Model performance comparisons, hyperparameter optimization results, and artifact management
- **Evidently Reports:** Data quality assessments, model drift detection, and production monitoring insights

## What Results Are Available

### Kestra Workflow Execution Results

- Execution duration and resource utilization metrics
- Task-level success rates and failure analysis
- Deployment success rates and rollback statistics
- End-to-end pipeline completion times

### MLflow Experiment Tracking Results

- Hyperparameter optimization runs with performance comparisons
- Model accuracy, precision, recall, and F1-score evolution
- Model versioning history and promotion workflow
- A/B testing results between model versions
- Model lineage and reproducibility documentation
- Performance benchmarks across different model architectures

### Evidently Monitoring Reports

- Training vs. production data distribution comparisons
- Feature drift detection and statistical significance tests
- Data completeness and quality score trends
- Anomaly detection results and alert triggers
- Real-time prediction quality metrics
- Model degradation detection and early warning signals
- Business impact measurements and KPI tracking
- Comparative analysis against baseline models

## I. How to Access Your Results
### Step 1: Review Kestra Dashboard

Navigate to your Kestra web. After running the workflows, the interface looks like this:

![flow_execution](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/workflow_results.png)

From this I can check:

- Execution History: Complete workflow run logs with timing and status. 
- Task Details: Individual task performance and error analysis
- Resource Usage: CPU, memory, and storage consumption patterns
- Integration Status: Health checks for MLflow and Evidently connections

_**From the image above we can identify an execution duration of 4 minutes and 53 seconds for the main modular workflow.**_ 

Completed workflows appear this way:

![completed_flow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/workflow_modular_successful.png)

Completed workflows imply subflow to be completed successfully. The illustration bellow shows the deployment subflow running as expected:

![completed_deployment_subflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/deployment_subflow.png)

### Step 2: Explore MLflow Experiments

Access your MLflow instance via Cloud Run to analyze:

- Experiment Comparison: Side-by-side model performance metrics
- Artifact Gallery: Model files, plots, and training visualizations
- Model Registry: Version control and deployment staging status
- Run Details: Parameter sweeps and optimization trajectories

Accessing the MLFlow service at _google cloud run_, we appreciate experiment tracking runs like this: 

![experiment_runs](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/experiment_tracking.png)

Attributes like model name, dataset used for training and testing, the code source and the amount of time used for training is expopsed at each run.

In MLFLow you will access the model and vectorizer used during training, as well as any other registered artifact. In my case, this is seen as:

![model_artifacts](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/model_artifacts_saved.png)

Comparing between models is also possible. You can access this functionality by selecting the models and then click in compare. A set of detailed chosen attributes are compared as in this example:

![model_comparison_mlflow](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/model_comparison_mlflow.png)

The model registry is also accessible from this interface as:

![model_registry](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/model_registry.png)

### Step 3: Examine Evidently Reports

Open your Evidently UI dashboard to review:

- Data Drift Reports: Statistical tests and visualization of feature changes
- Model Quality Reports: Performance degradation detection over time
- Target Drift Analysis: Label distribution shifts in production
- Classification Reports: Detailed confusion matrices and error analysis

By accessing to Evidently UI service running in _google cloud run_ and clicking on the desired project, you can access to the performance dashboard for the data and model monitored. In this interface you will get something like this: 

![evidently_dashboard](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_general_dashboard.png)

In addition, I decided to report 3 main metrics for the regression model trained: "RSME", "Mean Absolute Error", and "R² Score" in the dashboard built. At any report created, Evidently monitor the evolution of each metric both graphically and numerically. Diagrams like this are presented:

![metrics_dashboards](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_dashboard_metrics.png)

Synthetic data created with ChatGPT is used to simulate monthly data for the next year. Each point represents the model performance's at every month.

On the other hand, Evidently list all the reports created up to the moment when the option _reports_ is selected. The graphic interface list them as: 

![evidently_reports](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_general_reports.png)

Statistical tests and visualization of feature changes and Label distribution shifts in production are identified at each report as seen herebelow:

![eviently_report_dataset_drift](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_dataset_drift.png)

![eviently_report_data_drift](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_data_drift.png)

![eviently_report_error_distribution](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/orchestration/evidently_error_distribution.png)

Please recall this are results for a single report. Please review all the results for individual reports in service running.

## II. Key Performance Results

### Training models on base dataset only

The following table compares different regression models trained on the corn yield dataset. 
Lower RMSE, higher R², faster training time, and smaller model size indicate better performance.  

| Model              |  RMSE ↓ |   R² ↑   |  Training Time (s) ↓ | Model Size (MB) ↓ |
|--------------------|---------|----------|----------------------|-------------------|
| Linear Regression  | 42.18   | 0.8950   | 11.4                 | 0.275             |
| Ridge Regression   | 42.32   | 0.8943   | 7.9                  | 0.482             |
| Lasso Regression   | 42.85   | 0.8916   | 10.5                 | 0.389             |
| XGBoost Regressor  | 27.36   | 0.9558   | 38.6                 | 0.761             |

From the table above, no model is clearly better that the others. However, It's worth to say that: 

- **Higher performance model**: **XGBoost** (lowest RMSE, highest R²)  
- **Fastest to train**: Ridge Regression  
- **Smallest size**: Linear Regression  

Among the evaluated models, XGBoost Regressor demonstrated the highest predictive performance with the lowest RMSE (27.36) and the highest R² score (0.9558). These results indicate that XGBoost captures complex, non-linear relationships in the data more effectively than the linear, ridge, or lasso regressions. While Linear Regression trains faster and produces a smaller model footprint, its higher error and lower explanatory power make it less reliable for production use where accuracy in yield prediction is critical. Therefore, despite requiring more computational resources and producing a larger model, XGBoost is preferred because the accuracy gains outweigh the trade-offs in speed and size, ensuring more robust and trustworthy predictions for decision-making.

The performance of this _best model_ trained on base dataset when applied on next year data is as follows:

![Best_model_performace_base_dataset](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/monitoring/best_model_performance_base_data.png)

Although the XGBoost Regressor initially delivered strong performance, its accuracy declined significantly in the months following deployment. Within the first month, the MAE increased from 27.36 to 33, the R² dropped from 0.93 to 0.89, and the RMSE rose from 36 to 51. In the subsequent months, performance deteriorated further, with RMSE exceeding 55, R² falling below 0.88, and MAE surpassing 36. This decline is likely explained by data drift and concept drift: the distribution of input variables shifted after training, and the underlying relationship between features and corn yield changed over time. As a result, the model’s learned patterns from historical data became less representative of current conditions, leading to worse predictive performance.

In my monitoring workflow, a predefined email was set go get an alert when significant performance deterioration is detected. 

![ML_drift_report](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/monitoring/ML_drift_report.png)

### Training model on fresh dataset (current)

Due to the performance deterioration of this model at month 1, Retraining is executed. 

| Model                        |  RMSE ↓ |   R² ↑   |  Training Time (s) ↓ | Model Size (MB) ↓ |
|------------------------------|---------|----------|----------------------|-------------------|
| XGBoost Regressor retrained  | 37.44   | 0.9525   | 29.2                 | 0.785             |

The performance for a XGBoost Regressor retrained is the following:

![best_doel_retrained](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/Images/monitoring/best_model_performance_retrained.png)

After retraining, the model performance has increased significantly. In months following deployment, the MAE decreased from above 30 to bellow 15, the R² rised from 0.93 to 0.95 in average, and the RMSE rose from 50 to bellow 30. This performance represents fulfillment for new behaviour of future data. 

**Exposing the retrained model at this new data, No drift is detected.**

## III. Main Lesson Learned

- **Model selection must balance accuracy vs. efficiency:** although XGBoost is slower and larger, its superior predictive power made it the best choice for production.
- **Models degrade quickly in dynamic environments:** Even high-performing models lose accuracy when exposed to new, evolving data — especially in dynamic domains like agriculture.
- **Continuous monitoring is essential:** Evidently dashboards and automated alerts detected performance deterioration as early as the first month. Automated alerts (via email) and retraining workflows ensured timely interventions.
- **Retraining is a key resilience strategy:** Regular retraining on fresh data successfully recovered accuracy and stabilized performance metrics.
- **Pipeline reliability depends on orchestration + monitoring:** Kestra, MLflow, and Evidently together provide a robust ecosystem for sustainable MLOps in production.
- **Domain dynamics drive drift:** Variability in farming practices and external variables directly impacts yield predictions, highlighting the need for adaptive ML systems.

_Remember: These results represent a snapshot in time. Regular review and analysis of these metrics will drive continuous improvement in your MLOps pipeline performance and reliability._