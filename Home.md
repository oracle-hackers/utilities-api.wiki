# Welcome to the utilities-api wiki!


## Pages
- [Webhooks](https://github.com/oracle-hackers/utilities-api/wiki/Webhooks)
- [Errors](https://github.com/oracle-hackers/utilities-api/wiki/Error-messages-and-codes)

## Python examples

### Basic ping 
```py
import requests

req = requests.get('https://utilities.tk/ping') # sending a get request to the API

print(req.status_code) # printing the request's status code
print("\n"+req.text) # printing a new line and the request's responses' text
```
#### Output:
```
200

hacker!!
```


### Check token
```py
import requests

json_data = {
    'token':'OTEzNjA2NKLHdnJD8DJALTA0.YmNh1g.LGA32Zz1yOXrLSkdNHdjWofppoxA' # discord user token you want checked
}

req = requests.post('https://utilities.tk/check', json=json_data) # sending a post request with the token to the API

print(req.status_code) # printing the request's status code
print("\n"+req.text) # printing a new line and the request's responses' text
```
#### Output:
```
401

Account invalid!
```