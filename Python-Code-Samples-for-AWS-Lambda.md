# Connect to AWS HealthLake

``` python
import requests
import os,glob, ast
import json, time
from requests_auth_aws_sigv4 import AWSSigV4


base_url = "https://healthlake.us-east-2.amazonaws.com/datastore/DATA_STORE_ID/r4/"


aws_auth = AWSSigV4('healthlake',
           region='us-east-2',
           aws_access_key_id='ACCESS_ID',
           aws_secret_access_key='ACCESS_KEY') 

```


Note: 
DATA_STORE_ID:  replace with the data store id.
ACCESS_ID:  Developer access id
ACCESS_KEY:  Developer access key