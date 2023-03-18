# Webhook authentication 
Basic Authentication is required for most REST API calls.

Create post request to users/login to generate an access token.

```
POST /users/login returns { user, token }
success - 201
error - 400
{
    "email": "john@mail.com",
    "password": "johnspassword123@"
}
```
## Set the auth header in your request

Then include the access token in your header.
```
method: 'POST'
{
    uri: 'https://{{your-builderly-domain}}/webhook-auth',
    headers: {
        'Authorization': 'Bearer ' + token
    },
    json: true,
    body: {}
}
```

**Responses**
<br>`Success - status 201`
```
{ api_token }
```
`Error - status 400`
```
{ error_message }
```

## Set the X-API-TOKEN header in your requests

Then include the api token in your header.
```
method: 'ANY'
{
    uri: 'https://{{your-builderly-domain}}/webhook/{{action}}',
    headers: {
        'X-API-TOKEN': api_token
    },
    json: true,
    body: {}
}
```

<br>

Keep in mind, this endpoint requires admin privileges which can be set inside Builderly's admin dashboard.