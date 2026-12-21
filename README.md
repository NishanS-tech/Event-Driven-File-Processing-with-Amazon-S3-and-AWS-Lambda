
# AWS Serverless File Processing Automation using Amazon S3 and AWS Lambda

## Project Overview

This project demonstrates an event-driven, serverless file-processing workflow using Amazon S3 and AWS Lambda.

Whenever a text file is uploaded to the input S3 bucket, an AWS Lambda function is automatically triggered. The function reads the uploaded file, calculates the number of lines, words, and characters, generates a JSON report, and stores the processed report in a separate S3 output bucket.

## Architecture

```text
       Text File Upload
              |
              v
    Amazon S3 Input Bucket
     (lambda-input-2026)
              |
       S3 ObjectCreated
              |
              v
     AWS Lambda Function
       (S3FileProcessor)
              |
       Read and Process
         Text File
              |
              v
       Generate JSON
           Report
              |
              v
    Amazon S3 Output Bucket
     (lambda-output-2026)
              |
              v
       Processed JSON
           Report

       Amazon CloudWatch
       (Execution Logs)
```

## AWS Services and Technologies

- **Amazon S3:** Stores uploaded text files and generated JSON reports.
- **AWS Lambda:** Executes the file-processing function automatically.
- **AWS IAM:** Manages permissions for Lambda to access S3 resources.
- **Amazon CloudWatch:** Monitors Lambda executions and application logs.
- **Python:** Implements the file-processing logic.
- **Boto3:** AWS SDK for Python, used to interact with S3.

## AWS Resource Configuration

| Component | Configuration |
|---|---|
| Lambda Function | S3FileProcessor |
| AWS Region | Asia Pacific (Sydney) |
| Region Code | ap-southeast-2 |
| Input Bucket | lambda-input-2026 |
| Output Bucket | lambda-output-2026 |
| Input File | uploads/sample.txt |
| Output File | processed/uploads/sample.txt.json |
| Runtime | Python |

## Implementation Workflow

### 1. Create Amazon S3 Buckets

Created two S3 general-purpose buckets:

- `lambda-input-2026` – Stores uploaded text files.
- `lambda-output-2026` – Stores generated JSON reports.

### 2. Create AWS Lambda Function

Created a Python-based Lambda function named `S3FileProcessor`.

The function performs the following operations:

- Retrieves the uploaded text file from the input bucket.
- Reads and processes the file contents.
- Calculates line, word, and character counts.
- Generates a structured JSON report.
- Uploads the generated report to the output bucket.

### 3. Configure IAM Permissions

Configured the Lambda execution role with the required permissions:

- `s3:GetObject` – Read files from the input bucket.
- `s3:PutObject` – Write reports to the output bucket.
- CloudWatch Logs permissions – Record function execution logs.

### 4. Configure S3 Event Trigger

Configured an S3 ObjectCreated event notification to automatically invoke the Lambda function whenever a new file is uploaded to the input bucket.

### 5. Test the Workflow

Uploaded `sample.txt` into the input bucket:

```text
lambda-input-2026/
    uploads/
        sample.txt
```

The Lambda function was automatically triggered and processed the uploaded file.

### 6. Generate the JSON Report

The generated JSON report was stored in the output bucket:

```text
lambda-output-2026/
    processed/
        uploads/
            sample.txt.json
```

### 7. Monitor Using CloudWatch

Used Amazon CloudWatch Logs to monitor Lambda execution, identify errors, and verify successful report generation.

## Testing and Results

The workflow was successfully tested using `sample.txt`.

**Successful execution log:**

```text
S3 file processing started

Uploaded file: uploads/sample.txt

Report generated:
processed/uploads/sample.txt.json
```

**Final Result:**

- S3 upload successfully triggered the Lambda function.
- The text file was retrieved and processed.
- A JSON report was generated.
- The report was successfully stored in the output S3 bucket.
- Execution was verified through CloudWatch Logs.

## Troubleshooting

### Issue 1: KeyError – 'Records'

Initially, the Lambda function encountered a `KeyError: 'Records'` because the test invocation did not contain the expected S3 event structure.

**Learning:** Lambda test events must match the event structure expected by the handler.

### Issue 2: AccessDenied – GetObject

During execution, the Lambda function encountered an `AccessDenied` error while retrieving the uploaded file from Amazon S3.

**Cause:** The required S3 permissions were not configured on the IAM execution role actually assumed by the Lambda function.

**Resolution:**

1. Identified the IAM role used by the Lambda function.
2. Verified the role configuration.
3. Corrected the required S3 permissions.
4. Executed the workflow again.
5. Verified successful report generation through CloudWatch.

## Screenshots and Implementation Evidence

The following screenshots demonstrate the implementation and successful execution of the project.

### 1. CloudWatch Execution Logs

![CloudWatch Logs](screenshots/01-cloudwatch-execution-logs.png)

### 2. AWS Lambda Function Overview

![Lambda Function](screenshots/02-lambda-function-overview.png)

### 3. Amazon S3 Buckets

![S3 Buckets](screenshots/03-s3-buckets.png)

### 4. Input Bucket – Uploaded Files

![Input Bucket](screenshots/04-input-bucket-upload.png)

### 5. Output Bucket – Generated JSON Report

![Output Bucket](screenshots/05-output-bucket-report.png)

### 6. IAM Roles Configuration

![IAM Roles](screenshots/06-iam-roles.png)

## Skills and Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Implementing event-driven serverless architecture.
- Working with Amazon S3 buckets and objects.
- Developing Python-based AWS Lambda functions.
- Integrating AWS services using Boto3.
- Configuring IAM roles and permissions.
- Implementing automatic S3 event notifications.
- Monitoring applications using Amazon CloudWatch.
- Troubleshooting AWS access and execution errors.

## Conclusion

This project demonstrates how serverless computing can automate file-processing operations using Amazon S3 and AWS Lambda.

By implementing this workflow, I gained practical knowledge of AWS service integration, serverless architecture, IAM permissions, Python automation, and cloud monitoring.

It also helped me understand how to identify and resolve real-world AWS configuration and permission issues.

---

**Project:** AWS Serverless File Processing Automation  
**Cloud Platform:** Amazon Web Services (AWS)  
**Technologies:** Amazon S3, AWS Lambda, IAM, CloudWatch, Python, Boto3
