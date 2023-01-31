This page describes the design for processing of FHIR Data in AWS.

# Background
FHIR Data in the form of NDJSON files (https://fileinfo.com/extension/ndjson) are placed in AWS S3 buckets.
Each NDJSON file contains one fhir resource on each line.

# General Design
FHIR Data is in the AWS S3 buckets.  We use Python based lambda functions to process data as files are placed in S3 buckets.

## Lambda 1:  AWSFileMove
This lambda moves the NDJSON file from the source s3 Folder to a Process S3 Folder.

## Input Parameters to the Lambda
* Source S3 Bucket Name
* Destination S3 Bucket Name

## End Result from this Lamda
One NDJSON file is moved from the source s3 folder to the destination s3 bucket.