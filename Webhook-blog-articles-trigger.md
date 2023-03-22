# Model
```
{
    "id": {
        "type": "string",
        "required": "true"
    },
    "title": {
        "type": "string",
        "required": "true"
    },
    "url": {
        "type": "string",
        "required": "true"
    }, 
    "header": {
        "type": "string",
        "required": "true"
    } ,
    "description": {
        "type": "string",
        "required": "true"
    },
    "published": {
        "type": "boolean",
        "required": "true"
    },
    "author": {
        "type": "string",
        "required": "true"
    }
  }
```

# Method

## Retrieve multiple

**`GET /blogposts?ionic=true`**
```
method: 'GET'
{
    url: 'https://{{your-builderly-domain}}/blogposts?ionic=true',
    headers: {},
    json: true,
    body: {}
}
```

**Responses**
<br>`Success - status 200`
```
[{
    id,
    title,
    url,
    header,
    description,
    published,
    author      
}]
```
`Error - status 500`
```
{
    error_message
}
```

<br> `/webhook/blogposts` - Get all blog articles