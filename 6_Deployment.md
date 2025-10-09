# 🚀 Manual Deployment to Google Cloud Run and testing

This section explains how to manually deploy the predictive service model built as a Docker image stored in Google Artifact Registry (GAR) from the MlOps pipeline to a publicly accessible web service using Google Cloud Run.

## The service deployment follows as:

### Step 1: Verify the Docker Image in Artifact Registry

Confirm that your image is available:

```bash
gcloud artifacts docker images list \
  <REGION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>
```

### Step 2: Deploy to Cloud Run

Use the following command to deploy your image as a web service:

```bash
gcloud run deploy <SERVICE_NAME> \
  --image=<REGION>-docker.pkg.dev/<PROJECT_ID>/<REPO_NAME>/<IMAGE_NAME>:<TAG> \
  --region=<REGION> \
  --platform=managed \
  --allow-unauthenticated \
  --memory=512Mi \
  --port=9696
```

### Step 3: Access the Service

Once the deployment completes, Cloud Run will return a public URL like:

```bash
gcloud run services describe $SERVICE_NAME \
  --region=$REGION \
  --format='value(status.url)'
```

Open the URL in your browser to verify your service is online.

## Testing the service deployed

To test the model, The usage of the [test](https://github.com/bizzaccelerator/corn-yield-prediction/blob/main/test.ipynb) python notebook provided. 

> NOTE: Please adjust the `url` in the test.ipynb provided.

The last model deployed during this project is available at `url ='https://corn-predictor-service-453290981886.europe-west1.run.app/predict'`
