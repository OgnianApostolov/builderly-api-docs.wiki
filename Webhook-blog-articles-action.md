# Model

```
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
    "medias": [{
        "type": "string",
        "required": "true"
    }],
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
    },
    "url": {
        "type": "string"
    },
    "owner_id" : {
        "type": "string"
    }
}
```
# Methods


## Create new
<br>

**`POST 'https://{{your-builderly-domain}}/webhook/blogpost'`** req.body required
```
method: 'POST'
{
    url: 'https://{{your-builderly-domain}}/webhook/blogpost/reference_id',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: { 
        title: req.body.title,
        header: req.body.header,
        description: req.body.description,
        published: req.body.publishedAt ? true : false,
        reference_id: req.body.reference_id,
        url,
        owner_id: user._id
    }
}
```

**Responses**
<br>`Success - status 201`
```
{}
```
`Error - status 400`
```
{
    error_message
}
```

## Update single

**`PATCH 'https://{{your-builderly-domain}}/webhook/blogpost/reference_id'`**
```
method: 'PATCH'
{
    url: 'https://{{your-builderly-domain}}/webhook/blogpost/reference_id',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: blogpost
}
```

**Responses**
<br>`Success - status 200`
```
{ blogpost }
```
`Error - status 400`
```
{
    error_message
}
```
`Not found - status 404`
```
{}
```

## Delete single
**`DELETE 'https://{{your-builderly-domain}}/webhook/blogpost/reference_id'`**
```
method: 'DELETE'
{
    url: 'https://{{your-builderly-domain}}/webhook/blogpost/reference_id'',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: {}
}
```

**Responses**
<br>`Success - status 200`
```
{ blogpost }
```
`Not found - status 404`
```
{}
```
`Error - status 500`
```
{
    error_message
}
```