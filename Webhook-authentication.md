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

**`POST /webhook-auth`**

**Responses**
<br>`Success - status 201`
```
{ token }
```
`Error - status 400`
```
{ error_message }
```

Example usage:
<br> `/blogposts?ionic=true&collection=blogpost/News&sortBy=createdAt:-1` - Get blog articles from collection "News" and sort by newest.
<br> `/blogposts?ionic=true` - Get all blog articles

<br>

Keep in mind, this endpoint requires admin privileges which can be set inside Builderly's admin dashboard.