```
POST /webhook/send-push-notification
Success - 200 - Notification sent
Error - 400 - Bad request

{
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