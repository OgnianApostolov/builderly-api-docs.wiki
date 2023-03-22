```
POST /webhook/blogpost
Success - 201 Blogpost was successfully created
Error - 400 Bad request

PATCH /webhook/blogpost
Success - 200 Blogpost was successfully updated
Error - 400 Bad request

{
    "title": {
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
    },
    "medias": {
        "type": "string",
        "required": "true"
    },
    "collection": {
        "type": "string",
        "required": "true"
    },
    "published": {
        "type": "string",
        "required": "true"
    },
    "reference_id": {
        "type": "string",
        "required": "true"
    }
}

DELETE /webhook/blogpost
Success - 200 - Product was successfully removed
Error - 500 - Error

Either Blogpost.id or issuing system Blogpost.id
{
     "reference_id": {
        "type": "string",
        "required": "true"
    }
}
```