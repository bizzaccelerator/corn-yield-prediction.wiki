❓ # Frequently Asked Questions (FAQ)

This section gathers the most common questions from users and collaborators who are getting started with this MLOps project. It aims to clarify concepts, guide troubleshooting, and provide context for the overall workflow applied to real project. 

### 1. What is the main goal of this MLOps project?

The project’s objective is to demonstrate how machine learning can be integrated into a production-ready environment following best MLOps practices. It combines data management, model training, deployment, and monitoring within a reproducible and automated framework.

### 2. What technologies and tools are used in this project?

The project leverages a modern MLOps stack, including Python, Docker, MLflow, Kestra, and Evidently, all orchestrated within GCP cloud infrastructure. These tools work together to ensure scalability, traceability, and continuous delivery of ML solutions.

### 3. How can I reproduce the results locally or in the cloud?

Detailed setup instructions are provided in the Pre-requisites and Infrastructure Deployment sections. You can replicate the entire environment using Terraform scripts, allowing you to run the project on your cloud with minimal manual configuration.

### 4. How does the project ensure code quality and reliability?

Quality assurance is maintained through automated testing, linting, and CI/CD pipelines. Pre-commit hooks enforce code consistency, while integration tests and automated builds guarantee that updates do not break existing functionality.

### 5. How is model performance tracked and monitored?

All experiments are tracked using MLflow, which records parameters, metrics, and model artifacts. Additionally, Evidently is used to monitor data drift, model accuracy, and performance degradation over time, ensuring ongoing model reliability in production.

### 6. Can I contribute or adapt this project for my own use case?

Yes. The project structure is modular and can be easily extended or adapted but permissions are required. If you wish to contribute, please follow the contribution guidelines, run the required tests, and submit a pull request for review.