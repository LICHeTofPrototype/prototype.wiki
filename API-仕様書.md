# Get PNN API について  
 
## Resource URL   
https://192.168.2.105/api/get_pnn/  
##  Resource Information  
 | Question | Answer |  
 | ---- | --- |  
 | Http request method type | Get |
 | request format                 | json     |  
 | Requires authentication? | No       |  
 | Rate limited?                    | No       |  
  
 ## Parameters  
 | name | required | Description | default value | Example |  
 | ------ | ---------- | ------------ | -------------- | ---------- |
 | user_id | required| User's unique id |                      |  123 |  
 | measurement_id | required | Measurement id for user which discriminate this measurement from others |   | 123 |  
 | required_index | required | API sends a response of the data which have bigger array-index of data than required_index |   | 123 |     
  
 ## Example request  
https://192.168.2.105/api/get_pnn/1/1/0/  
 
 ## Response data format  
Pnn data object  
 * Pnn data object に関しては "Pnn data object" wikiを参照.
   
 ## Example response  
```php
[
    {
        "id": 99,
        "measurement": {
            "id": 1,
            "user": {
                "id": 1,
                "username": "napire",
                "first_name": "yuki",
                "last_name": "nakagawa",
                "login_count": 0
            },
            "location": "yokohama"
        },
        "pnn_time": 99.0,
        "pnn": 9801.0
    },
    {
        "id": 100,
        "measurement": {
            "id": 1,
            "user": {
                "id": 1,
                "username": "napire",
                "first_name": "yuki",
                "last_name": "nakagawa",
                "login_count": 0
            },
            "location": "yokohama"
        },
        "pnn_time": 100.0,
        "pnn": 10000.0
    }
]
```