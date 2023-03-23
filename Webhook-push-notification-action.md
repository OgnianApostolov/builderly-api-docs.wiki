# Model

```
"PushNotificationWebhook pushNotification_webhook": {
    "email": {
        "type": "string",
        "required": "true"
    },
    "header": {
        "type": "string",
        "required": "true"
    },
    "description": {
        "type": "string",
        "required": "true"
    }
}
```

# Methods


## Create new
<br>

**`POST 'https://{{your-builderly-domain}}/webhook/send-push-notification'`**
```
method: 'POST'
{
    url: 'https://{{your-builderly-domain}}/webhook/send-push-notification',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: {}
}
```

**Responses**
<br>`Success - status 201`
```
{ notification }
```
`Error - status 400`
```
{
    error_message
}
```