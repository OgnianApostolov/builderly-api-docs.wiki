```
POST /webhook/lead
Success - 201 - Lead was successfully created
Error - 400 - Bad request

PATCH /webook/lead
Success - 200 - Lead was successfully updated
Error - 400 - Bad request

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



DELETE /webhook/lead 
Success - 200 - Lead was successfully removed
Error - 500 - Error

Either Product.id or issuing system Product.id
```