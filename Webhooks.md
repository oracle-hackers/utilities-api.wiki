# Endpoints for manipulating discord webhooks

Current Available Endpoints:
- `/webhooks/check`
- `/webhooks/send`
- `/webhooks/delete`
- `/webhooks/spam`


## Python examples

### Check if a webhook url is valid
```py
import requests

data = {
    'webhookurl': 'https://discord.com/api/webhooks/978987262433972254/OeW9gbIMVUbH8gGPgy3gKvTPZhCiPHaHFqxrkQPJDIB4x8ECw1P1SVILCF-kSBtDDRra'
}

req = requests.post('https://utilities.tk/webhooks/check', json=data)

print(req.status_code)
print("\n"+req.text)
```
#### Output:
```
200

Valid webhook!
```

### Send message to webhook

```py
import requests

data = {
    'webhookurl': 'https://discord.com/api/webhooks/978987262433972254/OeW9gbIMVUbH8gGPgy3gKvTPZhCiPHaHFqxrkQPJDIB4x8ECw1P1SVILCF-kSBtDDRra',
    'message': 'hello'
}

req = requests.post('https://utilities.tk/webhooks/send', json=data)

print(req.status_code)
print("\n"+req.text)
```
#### Output:
```
200

Sent message to webhook!
```

### Delete a webhook

```py
import requests

data = {
    'webhookurl': 'https://discord.com/api/webhooks/978987262433972254/OeW9gbIMVUbH8gGPgy3gKvTPZhCiPHaHFqxrkQPJDIB4x8ECw1P1SVILCF-kSBtDDRra'
}

req = requests.post('https://utilities.tk/webhooks/delete', json=data)

print(req.status_code)
print("\n"+req.text)
```
#### Output:
```
200

Deleted webhook!
```