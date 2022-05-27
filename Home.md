# Welcome to the utilities-api wiki!


## Pages
- [User Tokens](https://github.com/oracle-hackers/utilities-api/wiki/User-Tokens)
- [Webhooks](https://github.com/oracle-hackers/utilities-api/wiki/Webhooks)
- [Networks](https://github.com/oracle-hackers/utilities-api/wiki/Networks)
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