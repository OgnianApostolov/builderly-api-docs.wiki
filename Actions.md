```
POST /webhook/lead - Customer Was Created
PATCH /webook/lead - Customer Was Updated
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



POST /webhook/product - Product was created
PATCH /webhook/product - Product was updated
"Product": {
    "name": {
        "type": "string",
        "required": "true"
    },
    "ribbon": {
        "type": "string"
    },
    "striked": {
        "type": "string"
    },
    "medias": {
        "type": "string",
        "required": "true"
    },
    "price": {
        "type": "string",
        "required": "true"
    },
    "description": {
        "type": "string",
        "required": "true"
    },
    "product_options": {
        "type": "string",
        "required": "true"
    },
    "options_name": {
        "type": "string",
        "required": "true"
    },
    "collection": {
        "type": "string",
        "required": "true"
    },
    "requires_shipping": {
        "type": "string",
        "required": "true"
    },
    "weight": {
        "type": "string",
        "required": "true"
    },
    "reference_id": {
        "type": "string",
        "required": "true"
    }
}

```