This page describes the design for processing of FHIR Data in AWS.

# Background
FHIR Data in the form of NDJSON files (https://fileinfo.com/extension/ndjson) are placed in AWS S3 buckets.
Each NDJSON file contains one fhir resource on each line.

# General Design
FHIR Data is in the AWS S3 buckets.  We use Python based lambda functions to process data as files are placed in S3 buckets.

***

## Lambda 1:  AWSFileMove
This lambda moves the NDJSON file from the source s3 Folder to a Process S3 Folder.

### Input Parameters to the Lambda
* Source S3 Bucket Name
* Process S3 Bucket Name

### End Result
One NDJSON file is moved from the source s3 folder to the destination s3 bucket.

### Kickoff
This lamda should be configured as a listener on the S3 source bucket and invoked when files land in the bucket.


***

## Lambda 2: AWSDataProcess
This lambda listens on the Process S3 Folder and starts processing one file. It picks FHIR resource from the file one line at a time. Then it calls the AWS HealthLake service to push the fhir resource into the health lake. Once a file has been successfully processed, the file is moved to the Final S3 Bucket.  If there are any errors while processing, the lambda moves the file to error s3 bucket and exits.

### Input Parameters to the Lambda
* Source S3 Bucket Name - (Process S3 Bucket)
* Error S3 Bucket Name
* Final S3 Bucket Name
* AWS HealthLake URL

### End Result
Data from an NDJSON file is pushed into AWS HealthLake.  
After successful processing, the file is moved to Final S3 Bucket.
For any errors during processing, the file is moved to Error S3 Bucket.

### Kickoff
This Lambda is scheduled for every 30 minutes using **AWS Event Bridge**.


***

## Lambda 3: AWSErrorProcessing
TBD


# References
https://github.com/RushUniversityMedicalCenter/aws-data-tools/wiki/Python-Code-Samples-for-AWS-Lambda
