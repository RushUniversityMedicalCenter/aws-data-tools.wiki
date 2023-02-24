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
Records that produce an error* will be logged to a flat file with the following columns:
JSON record, Error Code, Error Reason, timestamp (current time), file name

Error codes are defined as 4xx and 5xx.


### Records that are incompatible with FHIR
The records with a 400 error code will be written to:
a log file with the file name in the following format: error_bad_record_[YYYYMMDDTHHmmss].log
There will be only one of these files created for each run.

### Records not processed due to API service issues
The records with other error codes (error codes other than 400) will be written to:
a log file a log file with the file name in the following format: error_unprocessed_record_[YYYYMMDDTHHmmss].log
There will only be one of these files created for each run.

### Reprocessing
Records written to the 'error_unprocessed_record_xxxxxx.log' will go through another processing attempt.  This process will run once a day only.  The processed 'error_unprocessed_record' log file should be archived* once it is reprocessed.

There are three outcomes for a record being reprocessed:
1. Successful PUT operation:  Move onto the next record.
2. Error code 400:  Write record out to a error_bad_record_[YYYYMMDDHHmmss].log file and move onto next record.
3. Other error codes (not 400):  Write record out to a 'error_unprocessed_record_xxxxxx.log' file and move onto next record.

![AWS_Error_Processing](https://user-images.githubusercontent.com/72506809/218765590-22165e0d-d57a-40fa-97f7-91199a5223a4.JPG)


### Input Parameters to the Lambda (TBD)

### End Result (TBD)

### Kickoff (TBD)

*For archiving: move the file to an archive folder and delete it from the original location

## Lambda 4: AWSFileSplit
Due to lambdas having a 15 minute runtime limit, large files will have to be split into smaller files so that each lambda run can run under the 15 minute window.

### Input Parameters to the Lambda (TBD)

### End Result (TBD)

### Kickoff (TBD)



## Error Reporting and Processing Stats Reporting (TBD)
Each week the records in the 'error_bad_record_xxxxx.log' files should be consolidated into a report to send to the Epic team for review.
Aggregate and detailed view to see how many records were processed (daily, and file level)

# References
https://github.com/RushUniversityMedicalCenter/aws-data-tools/wiki/Python-Code-Samples-for-AWS-Lambda
