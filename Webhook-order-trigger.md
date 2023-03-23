# Model
```
"OrderWebhook order_webhook": {
  "finalized": {
    "type": "boolean",
    "required": "true"
  },
  "fulfilled": {
    "type": "boolean",
    "required": "true"
  },
  "paid": {
    "type": "boolean",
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
  "tax_identification_number": {
    "type": "string",
    "required": "true"
  },
  "notes": {
    "type": "string",
    "required": "true"
  },
  "value": {
    "type": "number",
    "required": "true"
  },
  "createdAt": {
    "type": "string",
    "required": "true"
  },
  "updatedAt": {
    "type": "string",
    "required": "true"
  },
  "owner_id": {
    "type": "string",
    "required": "true"
  },
  "delivery_method": {
    "type": "string",
    "required": "true"
  },
  "shipping_cost": {
    "type": "number",
    "required": "true"
  },
  "payment_method": {
    "type": "string",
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

**`GET /webhook/orders`**
```
method: 'GET'
{
    url: 'https://{{your-builderly-domain}}/webhook/orders',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: order_webhook
}
```

**Responses**
<br>`Success - status 200`
```
 [order_webhook ]
```
`Error - status 500`
```
{
    error_message
}
```