# Model
```
"Lead": {
    "firstname": {
        "type": "string",
        "required": "true"
    },
    "lastname": {
        "type": "string",
        "required": "true"
    },
    "email": {
        "type": "string",
        "required": "true"
    },
    "phone_number": {
        "type": "string",
        "required": "true"
    },
    "address": {
        "type": "string",
        "required": "true"
    },
    "address": {
        "type": "string",
        "required": "true"
    },
    "city": {
        "type": "string",
        "required": "true"
    },
    "state": {
        "type": "string",
        "required": "true"
    },
    "country": {
        "type": "string",
        "required": "true"
    },
    "zip_code": {
        "type": "string",
        "required": "true"
    },
    "lifetime_value": {
        "type": "number",
        "required": "true",
    },
    "addToNewsletter": {
        "type:": "number",
        "required": "true"    
    }
}
```

# Method

## Create new
<br>

**`POST /webhook/lead`** req.body required
```
method: 'POST'
{
    url: 'https://{{your-builderly-domain}}/webhook/lead',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: blogpost
}
```

**Responses**
<br>`Success - status 201`
```
{ req.body }
```
`Error - status 400`
```
{
    error_message
}
```