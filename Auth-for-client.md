### URL
oauth/token

### Method
POST

### FORM_PARAMS (in body)
grant_type = client_credentials<br/>
client_id = client-id<br/>
client_secret = client-secret<br/>
scope = your-scope<br/>

### Success
returns updated doctor proffesional data
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "token_type": "Bearer",
    "expires_in": 31622400,
    "access_token": "token here",
    "refresh_token": "token here"
}
```

### Errors
**httpStatusCode**: 401<br/>
**Example:**
```
{
    "error": "invalid_credentials",
    "error_description": "The user credentials were incorrect.",
    "message": "The user credentials were incorrect."
}
```


**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**

**httpStatusCode**: 422<br/>
**Example:**
```
{
    "message": "The given data was invalid.",
    "errors": {
        "name": [
            "Поле Имя обязательно для заполнения."
        ]
    }
}
```

