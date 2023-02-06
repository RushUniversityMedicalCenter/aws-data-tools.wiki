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


## Note: 
DATA_STORE_ID:  replace with the data store id 

ACCESS_ID:  Developer access id

ACCESS_KEY:  Developer access key


# Read NDJSON file and call healthlake
``` python
for filename in glob.glob(os.path.join('FOLDER_NAME/', '*.ndjson')):
    print(filename)
    # Using readlines()
    f = open(filename, 'r')
    Lines = f.readlines()
    count = 0
    # Strips the newline character
    for line in Lines:
        count += 1
        line = line.strip()
        print(line)
        payload = json.loads(line)
        resourceType = payload['resourceType'] 
        res_id = payload['id']
        # Ensure FHIR ID is capped at 64 characters
        if len(res_id) > 64:
            res_id = res_id[0:63]
            payload['id'] = res_id

        # Read the resource type from the payload and use it in the FHIR URL
        url = base_url +  '/' + resourceType  + '/' + res_id
        print(url)
        
        payload_str = json.dumps(payload)

        encoded_data = json.dumps(payload_str).encode('utf-8')

        response = requests.request("PUT", url, auth=aws_auth, data=payload_str,headers={"Content-Type":"application/json"})
        print(response.status_code)
        if response.status_code == 200:
            print("Put Succeeded")
        print("Response from HealthLake="+str(response.status_code))
        print("Response from HealthLake="+response.reason)
        print("++++++")
        i = i + 1
        print(i)
```