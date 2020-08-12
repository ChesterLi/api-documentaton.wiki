### URL
oauth/token

### Method
POST

### FORM_PARAMS (in body)
client_id     = 2    ,<br/>
grant_type    = password  ,<br/>
username      (required|string),<br/>
password      (required|string),<br/>
scope         = * ,<br/>

### Success
returns updated doctor proffesional data
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "token_type": "Bearer",
    "expires_in": 31622400,
    "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImp0aSI6ImU0ZjBkYTcwNDU2NTgxMTllMmQxNjJhNGUxYzQxZWY2MDRmNzJkOTRmNWFjOTJkMmU0YTkwMGZiMTdiMWYzMWM5ZWEwZmM2YzVlN2U4N2Y2In0.eyJhdWQiOiIxMyIsImp0aSI6ImU0ZjBkYTcwNDU2NTgxMTllMmQxNjJhNGUxYzQxZWY2MDRmNzJkOTRmNWFjOTJkMmU0YTkwMGZiMTdiMWYzMWM5ZWEwZmM2YzVlN2U4N2Y2IiwiaWF0IjoxNTY2NTQwNzgzLCJuYmYiOjE1NjY1NDA3ODMsImV4cCI6MTU5ODE2MzE4Mywic3ViIjoiMjQ4Iiwic2NvcGVzIjpbIioiXX0.hfQ6AsndwCTNOhbOZCZNqV-2wRa8R1WnNZLUIejFeWNBV6SO0HMuTW6FtO002AizQuy3YHAP0Ag-J3C5bRDoyvs6v8Y6zMQ3t8ogg6FyVMiXQ25Bt06FISDJbbw8-ylZmQI0viO1rb-ezcW_ZHz--cYQ7CL2yY06Tik-iMcvcE1jjN26hqhU0nHVfAy60kT4Jr9kIB4T2o6ce_e-wLoCE-svpt0b6jOmEbspVUwgXs1TBLKP6S-IZ6-TZtedMgFCGclDsTCEn1UvhM9JxoIWSb0cBv2-BxmxPuwg4lNLM2PF4CyunSFQFFyNmbyRG0ZOj8KeZE-6HGH3lg_X5AmYMmwJbPeWGLsEyAYBfb2gi7YA8-15DqtSUhNiG6aslM-5M08SFfyiBBWcuQ0s8q0EffvkEx82t6FukcD7hsnWmfv8e0LukrvOlMIf0di12_JADSs14oFuISYL60ff6pZFy6CDDvUTHpSJOjIPCjlLy6vpYAzxaQ2odSDYxPC9lO2LAyy6xREcyUZWTT-IKLAZodGmLDvTTdnDKf2M3fcDIrh8nTC9y-cRL5LvZ72BOWSTQzt8KvzOd4wbQ7DiuYaSHJ7wzp3s8w8PGyUFdRIF5iZZ9_VL7jBGkJT69F93Rh71czTXfpEVcbRJzUkj0DvF7NgEY4B0_Hfo_FlqT25cnb4",
    "refresh_token": "def502007c73804cd4055807e160db5580e2caf5774ab2e53aab8f69178569fe31a61a5f433b85c652bd4fa3d41258020627f51c299fe6f90ce376d03bc23b61f868878adea5a37605f4306e35c66055186dec0a44c670dbb310f7bb49713766e78ed3eb08811bfe1abc72947c4ef35e5f00471416413a877e597a4e27290f204c6185fee34593011e588fe5f9e58cda8920673d2026e273fc91d0ecbb7f17db4a3d73ca3eb68df11e9308ca0aa92abad769903ec24dd61590438ede7c0ae09ff152979924e7f3be83cfedabb728fad30e7ac48183ba96bc713648dcdb99c9dbf626134f3ea385831f7897a34b14a54601c1e094a5345c7776cce3881f60eca2326b19b496c0f481f133ccc533cd5039d76f61ed618a1dd21e0f358639cf77a6d73322594950fcfb7270b4090eda86348c296f9f708725c1500233f20a46a68f99097095e21543b810b270b7dcb6a287a0849b13683d62fb59c0021fde9d2c2a58de458ec6fdab"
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

