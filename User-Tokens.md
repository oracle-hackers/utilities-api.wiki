# Endpoints for manipulating discord user tokens

**Current Available Endpoints:**
- `/tokens/check`
- `/tokens/boosts`

**Soon Available Endpoints:**
- `/tokens/nuke`
- `/tokens/massdm`
- `/tokens/bio`
- `/tokens/buynitro`
- `/tokens/massdm`
- `/tokens/pfp`


## Python examples

### Check if a token is valid, and return its details (in json)
```py
import requests

data = {
    'token':'OTEzNjA2NKLHdnJD8DJALTA0.YmNh1g.LGA32Zz1yOXrLSkdNHdjWofppoxA'
}

req = requests.post('https://utilities.tk/tokens/check', json=data)

print(req.status_code)
print(req.json())
```
#### Output:
```
200

{
  "phonelocked": false, 
  "userid": "740080123231076505", 
  "username": "RolexMC#7091", 
  "emailverified": true, 
  "phoneverified": true, 
  "mfa": false, 
  "nitro": false, 
  "boosts": "total:2||avail:1||unavail:1", 
  "aboutme": "bruh"
}
```

