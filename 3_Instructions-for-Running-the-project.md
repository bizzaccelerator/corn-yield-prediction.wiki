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


