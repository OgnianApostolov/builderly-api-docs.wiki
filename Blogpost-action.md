```
POST /webhook/blogpost
Success - 201 - Blogpost was successfully created
Error - 400 - Bad request

PATCH /webhook/blogost
Success - 200 - Blogpost was successfully updated
Error - 400 - Bad request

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
    "collectiion": {
        "type": "string",
        "required": "true"
    },
    "publishedAt": {
        "type": "string",
        "required": "true"
    },
    "reference_id": {
        "type": "string",
        "required": "true"
    }
}
```