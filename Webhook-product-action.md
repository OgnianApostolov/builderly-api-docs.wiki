```
POST /webhook/product - Product was created
Success - 201 - Product was successfully created
Error - 400 - Bad request

PATCH /webhook/product - Product was updated
Success - 200 - Product was successfully updated
Error - 400 - Bad request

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





DELETE /webhook/product
Success - 200 - Product was successfully removed
Error - 500 - Error

Either Product.id or issuing system Product.id
{
    "reference_id": {
        "type": "string",
        "required": "true"
    }
}
```