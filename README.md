# Deploy and Monitor a Machine Learning Workflow for Image Classification

This project demonstrates how to build and deploy an end-to-end machine learning workflow for image classification using AWS services. The workflow uses a SageMaker-trained model to classify images of bicycles and motorcycles from the CIFAR-100 dataset. The entire process is orchestrated using AWS Step Functions and AWS Lambda.

## Project Overview

The goal of this project is to create a serverless, event-driven machine learning workflow that can:

1.  **Extract and process image data** from an S3 bucket.
2.  **Run inference** on the image using a deployed SageMaker model.
3.  **Filter predictions** based on a confidence threshold.
4.  **Monitor the model's performance** over time using SageMaker Model Monitor.

## Architecture

The workflow consists of the following components:

*   **AWS Lambda Functions**: Three Lambda functions are used to handle different parts of the workflow:
    *   `serialiseImageData`: Retrieves an image from S3, encodes it in base64, and passes it to the next step.
    *   `classifyImage`: Takes the image data, runs inference using a SageMaker endpoint, and returns the prediction.
    *   `modelThreshold`: Filters the prediction based on a confidence threshold. If the confidence is too low, the workflow fails.
*   **AWS Step Functions**: A Step Function orchestrates the execution of the Lambda functions in the correct order.
*   **Amazon SageMaker**: Used to train and deploy the image classification model. The `starter.ipynb` notebook provides the code to train and deploy the model.
*   **Amazon S3**: Used to store the training data, the trained model, and the data captured by SageMaker Model Monitor.

## Setup and Deployment

To set up and deploy this project, follow these steps:

1.  **Set up the SageMaker Environment**:
    *   Open the `starter.ipynb` Jupyter notebook in a SageMaker notebook instance.
    *   Run the notebook cells to install dependencies, download and process the CIFAR-100 dataset, and upload the data to S3.

2.  **Train and Deploy the Model**:
    *   Continue running the cells in `starter.ipynb` to train the image classification model using SageMaker.
    *   Deploy the trained model to a SageMaker endpoint. The endpoint name will be used in the `classifyImage` Lambda function.

3.  **Create and Configure the Lambda Functions**:
    *   The code for the three Lambda functions is provided in the `lambda.py` file.
    *   Create three new Lambda functions in the AWS Management Console with a Python 3.8 runtime.
    *   Copy the code for each function into its respective Lambda function.
    *   **Permissions**: Ensure that the Lambda functions have the necessary IAM permissions to interact with S3 and SageMaker. You can use the same role that was created for the SageMaker notebook instance.
    *   **Dependencies**: The `classifyImage` Lambda function requires the SageMaker SDK. You will need to package this dependency and upload it as a Lambda layer.

4.  **Create the Step Function**:
    *   The `asl.json` file contains the Amazon States Language definition for the Step Function.
    *   In the AWS Step Functions console, create a new state machine and import the `asl.json` definition.
    *   Ensure that the Lambda function ARNs in the Step Function definition are updated to match the ARNs of the functions you created.

## Usage

To run the workflow, start a new execution of the Step Function in the AWS Management Console. Provide an input JSON object with the following structure:

```json
{
  "s3_bucket": "YOUR_S3_BUCKET_NAME",
  "s3_key": "test/bicycle_s_000513.png"
}
```

The workflow will then execute, and you can monitor its progress in the Step Functions console. If the model's confidence in the prediction is above the threshold, the execution will succeed.

## Monitoring

This project uses **SageMaker Model Monitor** to capture inference data and monitor the model's performance. The `starter.ipynb` notebook sets up a `DataCaptureConfig` to capture 100% of the requests and responses. The captured data is stored in the S3 bucket specified in the notebook.

You can analyze the captured data to detect data drift and monitor the model's accuracy over time. The notebook provides an example of how to download and visualize the captured data.
