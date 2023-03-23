# Model
```
{ 
    "lifetime_value": {
        "type": "number",
        "required": "true"
    },
    "organization_name": {
        "type": "string",
        "required": "true"
    },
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
    "createdAt": {
        "type": "datetime",
        "required": "true"
    },
    "updatedAt": {
        "type": "datetime",
        "required": "true"
    },
    "tax_identification_number": {
        "type": "string",
        "required": "true"
    },
    "last_order_value": {
        "type": "number",
        "required": "true"
    },
    "id": {
        "type": "string",
        "required": "true"
    }
}
```

# Method

## Retrieve multiple

**`GET /webhook/leads`**
```
method: 'GET'
{
    url: 'https://{{your-builderly-domain}}/webhook/leads',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: lead_webhook
}
```

**Responses**
<br>`Success - status 200`
```
[ lead_webhook ]
```
`Error - status 500`
```
{
    error_message
}
```