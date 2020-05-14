_Authorization is required (you have to send authorization  header with success token)_<br/>

### Scopes
read-only-user

### URL
api/user

### Method
GET

### Parametrs
phone = string - Returns users with requested phone<br/>

### Success
**httpStatusCode**: 200<br/>
**Response exapmle**:<br/>
 ```
{
    "data": [
        {
            "id": 1701,
            "firstname": "ololol1test",
            "lastname": "ololol1test",
            "patronymic": null,
            "birthday": null,
            "phone": "77772090306",
            "showing_phone": "",
            "email": "zhenya.p@idoctor.kz",
            "doctor_id": 566790,
            "roles": [
                4,
                1,
                6,
                3,
                9,
                10
            ],
            "created_at": "2019-09-26T07:30:44.000000Z",
            "updated_at": "2020-02-11T10:11:17.000000Z"
        }
    ],
    "links": {
        "first": "http://cabinet.idoctor.local/api/user?page=1",
        "last": "http://cabinet.idoctor.local/api/user?page=1",
        "prev": null,
        "next": null
    },
    "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "http://cabinet.idoctor.local/api/user",
        "per_page": 20,
        "to": 1,
        "total": 1
    }
}
```

### Error
**httpStatusCode**: 404<br/>
**"errors": "Not Found!"**